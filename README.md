# Galaxy Particle System

우주/은하 테마의 인터랙티브 파티클 시스템입니다.  
마우스로 중력장을 형성하고, 파티클과 상호작용하며, 별자리 연결선이 실시간으로 그려집니다.

---

## 실행 환경

- **OS**: Windows 10 / 11
- **런타임**: 별도 설치 불필요 (exe 포터블 실행 가능)
- **개발 환경**: Node.js 18+, npm 9+ (소스에서 빌드 시)

## 설치 절차

### 방법 1: exe 실행 (권장)

1. [Releases](../../releases) 페이지에서 `GalaxyParticleSystem.exe` 다운로드
2. 다운로드한 exe 파일 실행
3. 관리자 권한 **불필요**

### 방법 2: 소스에서 실행

```bash
git clone https://github.com/<username>/particle-galaxy.git
cd particle-galaxy
npm install
npm start
```

### 방법 3: 브라우저에서 직접 실행

`src/index.html` 파일을 브라우저에서 직접 열어도 동작합니다.

## 실행 방법

1. 프로그램 실행 후 전체 화면에 우주 배경이 나타남
2. 마우스를 움직이면 파티클이 끌려옴
3. 클릭하면 폭발 효과 발생
4. 키보드로 모드 전환 가능

## 조작법

| 입력 | 동작 |
|------|------|
| 마우스 이동 | 중력장 형성 (파티클 끌어당기기/밀어내기) |
| 클릭 | 폭발 효과 (50개 파티클 방출) |
| 스페이스바 / 우클릭 | ATTRACT ↔ REPEL 모드 전환 |
| `1` 키 | Blue 컬러 모드 |
| `2` 키 | Purple 컬러 모드 |
| `3` 키 | Rainbow 컬러 모드 |
| `F11` | 전체 화면 전환 (exe 실행 시) |

## 관리자 권한

**불필요** — 일반 사용자 권한으로 실행 가능합니다.

## 기술 스택

- HTML5 Canvas API
- Vanilla JavaScript (라이브러리 없음)
- Electron (데스크톱 패키징)

## 프로젝트 구조

```
particle-galaxy/
├── src/
│   └── index.html      # 메인 소스코드 (단일 파일)
├── main.js             # Electron 메인 프로세스
├── package.json        # 프로젝트 설정
├── README.md           # 이 파일
└── report.html         # 프로젝트 보고서
```
