# 5-guard
심리학(앵커링 지연 트랩)과 뇌과학(도파민 변주 경고 UX)을 결합한 5중 AI 보안 게이트웨이 시뮬레이터 프로토타입
import csv, difflib, ipaddress, json, os, random
from datetime import datetime, timedelta

TRUST_DB = {"kim_daeri": 85, "new_intern": 55}
AUTH_PIN = {"kim_daeri": "1234", "new_intern": "5678"}
DANGER = ["select", "drop", "<script>", "../", "admin", "hack", "' or 1=1"]
BL_FILE, LOG_FILE = "blacklist.json", "audit_log.csv"

def load_bl():
    if not os.path.exists(BL_FILE): return {}, False
    try:
        with open(BL_FILE, "r", encoding="utf-8") as f:
            now = datetime.now()
            return {k: v for k, v in json.load(f).items() if datetime.strptime(v["exp"], "%Y-%m-%d %H:%M:%S") > now}, False
    except Exception as e:
        print(f"[치명적 경고] 블랙리스트 파일 손상({e})! 임시 메모리 모드로만 동작합니다.")
        return {}, True

def save_bl(bl, locked):
    if locked: return
    with open(BL_FILE + ".tmp", "w", encoding="utf-8") as f: json.dump(bl, f, ensure_ascii=False, indent=2)
    os.replace(BL_FILE + ".tmp", BL_FILE)

def log_csv(ip, uid, data, hr, status, detail):
    exists = os.path.exists(LOG_FILE)
    s = lambda x: f"'{x}" if str(x).lstrip()[:1] in ("=", "+", "-", "@") else str(x)
    with open(LOG_FILE, "a", newline="", encoding="utf-8-sig") as f:
        w = csv.writer(f)
        if not exists: w.writerow(["시간", "시뮬IP", "ID", "데이터", "시각", "결과", "사유"])
        w.writerow([datetime.now().strftime("%Y-%m-%d %H:%M:%S"), s(ip), s(uid), s(data), f"{hr}시", status, detail])

def run():
    bl, locked = load_bl()
    ip_fails, id_fails = {}, {}
    print(f"=== [5-Guard v5.8 프로토타입] 시뮬 차단 IP: {len(bl)}개 (종료: '종료') ===")
    while True:
        ip = input("\n[IP 시뮬] IPv4 입력 (엔터=자동랜덤IP / 종료='종료'): ").strip()
        if ip == "종료": break
        if not ip:
            ip = f"192.168.0.{random.randint(10, 250)}"
            print(f"  -> 자동 생성된 테스트 IP: {ip}")
        try: ipaddress.IPv4Address(ip)
        except ValueError: print("[오류] 올바른 IPv4 주소를 입력하세요!"); continue

        if ip in bl:
            print(f"[0초 IP 입구 컷 시뮬레이션!] 차단된 IP입니다 (만료: {bl[ip]['exp']})")
            log_csv(ip, "BLOCKED_IP", "입구컷", 0, "IP_BLOCKED", "인증 전 선(先) 차단"); continue

        uid = input("[ID 입력] (kim_daeri / new_intern / hacker): ").strip()
        m = difflib.get_close_matches(uid, TRUST_DB.keys(), n=1, cutoff=0.5)
        if m and m[0] != uid and input(f"[오타] '{m[0]}' 맞나요? (y/n): ").lower() == "y": uid = m[0]

        pin = input("[PIN 입력] (데모용 고정값): ").strip()
        reg, valid = uid in TRUST_DB, TRUST_DB.get(uid) and AUTH_PIN.get(uid) == pin

        if reg and not valid:
            ip_fails[ip] = ip_fails.get(ip, 0) + 1
            id_fails[uid] = id_fails.get(uid, 0) + 1
            if ip_fails[ip] < 3 and id_fails[uid] < 3:
                print(f"[인증 실패] PIN 불일치 (IP누적:{ip_fails[ip]}/3회, 계정전체IP합산누적:{id_fails[uid]}/3회)")
                log_csv(ip, uid, "PIN_FAIL_ONLY", 0, "AUTH_FAIL", f"PIN 선(先) 검증 오류 (IP:{ip_fails[ip]}, ID:{id_fails[uid]})"); continue
            print("[경고] IP 또는 계정 PIN 3회 실패 누적으로 침입자 간주, 미궁 차단 경로로 전환합니다!")

        data = input("[데이터 입력]: ").strip()
        if not data:
            if valid: print("[주의] 빈칸은 전송할 수 없습니다."); continue
            data = "EMPTY_PAYLOAD_ATTACK"
        hr_in = input("[시간 입력] (0~23, 새벽=3): ").strip()
        hr = int(hr_in) if hr_in.isdigit() and 0 <= int(hr_in) <= 23 else 14

        danger, dawn = any(w in data.lower() for w in DANGER), (2 <= hr <= 4)

        if valid:
            ip_fails[ip], id_fails[uid] = 0, 0
            if danger:
                msg = random.choice([f"[친절] {uid}님, 위험 명령어라 봐드렸어요 😊", f"[유머] {uid}님, 0.1초 컷 했습니다 ㅋㅋ 😎", f"[극대노] 야 {uid}!! 서버 날릴 셈이야?! 🔥"])
                print(msg); log_csv(ip, uid, data, hr, "STAFF_WARN", "직원 경고")
            elif dawn and TRUST_DB[uid] < 80:
                print(f"[새벽 보류] {uid}님, 관리자 추가 승인 필요"); log_csv(ip, uid, data, hr, "DAWN_HOLD", "저신뢰 새벽 보류")
            elif dawn:
                print(f"[야근 승인 시뮬레이션] {uid}님, 5번 감시자 AI 예외 통과 연출!"); log_csv(ip, uid, data, hr, "ALLOW_DAWN", "야근 보호 통과")
            else:
                print(f"[1단 기어 통과] {uid}님, 정상 승인 (AI 호출 0회)"); log_csv(ip, uid, data, hr, "ALLOW", "정상 통과")
        else:
            mode_txt = "임시차단-파일잠금" if locked else "30일차단-저장완료"
            print(f"[앵커링 미궁 연출] 1번(0.1s 미끼) -> 2~4번(7.5s 자원고갈) -> 5번(5.0s 동결) = 총 12.6초 지연 박제! ({mode_txt})")
            bl[ip] = {"uid": uid, "exp": (datetime.now() + timedelta(days=30)).strftime("%Y-%m-%d %H:%M:%S")}
            save_bl(bl, locked); log_csv(ip, uid, data, hr, "IP_BLOCKED", f"미궁 차단 시뮬 ({mode_txt}, 12.6초)")

if __name__ == "__main__": run()



























import os, unittest
from unittest.mock import patch
import guard_v58 as app

class Test5Guard(unittest.TestCase):
    def setUp(self):
        for f in (app.BL_FILE, app.LOG_FILE):
            if os.path.exists(f): os.remove(f)

    def tearDown(self):
        for f in (app.BL_FILE, app.LOG_FILE):
            if os.path.exists(f): os.remove(f)

    def test_1_pin_3_fails_and_empty_bypass_blocked(self):
        inputs = [
            "192.168.0.10", "kim_daeri", "9999",
            "192.168.0.10", "kim_daeri", "9999",
            "192.168.0.10", "kim_daeri", "9999", "", "14",
            "종료"
        ]
        with patch("builtins.input", side_effect=inputs):
            app.run()
        bl, _ = app.load_bl()
        self.assertIn("192.168.0.10", bl)

    def test_2_valid_login_resets_fail_count(self):
        inputs = [
            "192.168.0.20", "kim_daeri", "9999",
            "192.168.0.20", "kim_daeri", "1234", "정상업무", "14",
            "종료"
        ]
        with patch("builtins.input", side_effect=inputs):
            app.run()
        bl, _ = app.load_bl()
        self.assertNotIn("192.168.0.20", bl)

    def test_3_corrupted_file_locks_saving(self):
        with open(app.BL_FILE, "w", encoding="utf-8") as f:
            f.write("{CORRUPTED_JSON_DATA!!!")
        inputs = ["192.168.0.30", "hacker", "0000", "DROP", "3", "종료"]
        with patch("builtins.input", side_effect=inputs):
            app.run()
        with open(app.BL_FILE, "r", encoding="utf-8") as f:
            self.assertEqual(f.read(), "{CORRUPTED_JSON_DATA!!!")

if __name__ == "__main__":
    unittest.main()
