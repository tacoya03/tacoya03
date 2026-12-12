<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=230&section=header&text=SungMin's%20WorkSpace&fontSize=46&fontColor=e0e0e0&fontAlignY=36&desc=Semiconductor%20%E2%80%A2%20Embedded%20%E2%80%A2%20OpenCV&descSize=18&descAlignY=56&animation=fadeIn" />
</p>
<h2 align="center">👋 Hello, I'm SungMin</h2>

<p align="center">
  <b>칩 안에서 일어나는 일부터 그 위에서 돌아가는 코드까지</b><br>
  반도체를 중심으로 하드웨어와 소프트웨어를 함께 공부하고 있습니다 🔬
</p>

---
### 📖 Fields of Study

<p align="center">
  <img src="https://img.shields.io/badge/Semiconductor-8E44AD?style=flat-square&logo=probot&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Embedded-00878F?style=flat-square&logo=arduino&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" height="28" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" height="28" />
</p>

---
### 🏅 Experience

- 👑 **컴퓨터공학전공 제6대 학회장** (*Algorithm*)
- 🚀 **코딩동아리 "HAM" 회장**

---
### 🎨 Hobby

- 🥋 **태권도** (Taekwondo)
- 💡 **무대 조명 오퍼레이팅** (Stage Lighting Operating)

---
### 🚀 Project 1

### 🏢 방문자 확인 시스템

얼굴 인식으로 **등록자는 자동 출입**, **미등록자는 카운터로 안내**하는 기업 방문자 확인 시스템

카메라에 사람이 들어오면 YOLO로 사람인지 먼저 판별하고, 얼굴 특징을 등록된 얼굴과 비교해 등록자인지 판정합니다.
판정 결과에 따라 안내 화면을 띄우고, 아두이노 모형 문을 열거나 닫은 뒤 방문 기록을 SQLite에 저장합니다.

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/YOLOv8-111F68?style=flat-square" />
  <img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white" />
</p>

```
📷 카메라 → 🔍 YOLO 사람 판별·추적 → 🙂 얼굴 인식·다수결 → ↔️ 고개 돌리기 확인
        → 💬 웹 안내 화면 · 🚪 아두이노 모형 문 · 🗄️ 방문 기록 → 📊 관리자 모드 (휴대폰)
```

- 🔍 **사람 판별·얼굴 인식**: YOLO로 사람을 찾고, 여러 프레임의 결과를 다수결로 모아 오인식을 줄임
- ↔️ **고개 돌리기 확인**: 등록자는 화면 안내에 따라 고개를 돌려야 통과 (사진으로 속이는 것 방지)
- 🚪 **모형 출입문**: 등록자는 문이 자동으로 열리고, 통과를 감지하면 다시 닫힘
- 🌐 **웹 안내 화면**: 노트북 브라우저 전체 화면에 카메라 영상과 안내 카드 표시
- 🔐 **관리자 모드**: 휴대폰에서 PIN으로 접속해 방문 기록·사진을 조회하고, 문을 직접 열고 닫음

[🔗 Repository](https://github.com/VisitorVerification)

---
### 🚀 Project 2

### 🐈 고양이 돌봄 시스템 (Cat's Eyes)

라즈베리파이 4를 활용한 스마트 고양이 돌봄 시스템

카메라로 밥그릇과 화장실 구역을 지켜보며 고양이가 언제, 얼마나 머물렀는지를 하루 루틴으로 기록합니다.
보호자가 집에 없어도 식사·배변 상황을 확인하고, 필요한 순간에 알림을 받을 수 있습니다.

<p>
  <img src="https://img.shields.io/badge/Raspberry%20Pi%204-A22846?style=flat-square&logo=raspberrypi&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/YOLO26n-111F68?style=flat-square" />
  <img src="https://img.shields.io/badge/NCNN-4B8BBE?style=flat-square" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" />
</p>

```
📷 USB 카메라 → ✂️ 밥그릇·화장실 구역 자르기 → 🤖 YOLO 고양이 감지 (강아지 구분)
        → ⏱️ 머문 시간 계산 → 🍽️ 식사·배변 기록 (SQLite) → 🔔 밥 시간·청소 알림 · 🌐 웹 화면
```

- 🔴 **레이저 자동 놀이**: 레이저로 고양이와 자동으로 놀아 줌
- 🤖 **AI 기반 고양이 감지**: YOLO로 밥그릇·화장실 구역의 고양이를 찾고, 같은 자리의 강아지와 구분
- 🍽️ **식사 및 배변 기록**: 구역에 일정 시간 이상 머물면 식사·배변 1회로 기록
- 🔔 **알림 기능**: 밥 시간, 화장실 청소가 필요할 때 알림

[🔗 Repository](https://github.com/Cat-s-Eyes)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" />
</p>
