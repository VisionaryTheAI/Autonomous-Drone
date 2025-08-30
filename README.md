# AI 기반 GPS-Denied 환경 드론 정밀 착륙 시스템
### (AI-based Drone Precision Landing in GPS-Denied Environments)

![Python](https://img.shields.io/badge/Python-3.9-3776AB?style=for-the-badge&logo=python)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-5C3EE8?style=for-the-badge&logo=opencv)
![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)



## 📜 프로젝트 개요 (Overview)

본 프로젝트는 **GPS 신호가 없는(GPS-Denied) 환경**에서 드론이 오직 **카메라 비전**에만 의존하여 지정된 목표 지점에 **정밀하게 자동 착륙**하는 시스템을 구현합니다. 

이는 GPS 교란과 같은 현대전의 위협 상황이나 실내/지하 공간에서의 드론 운용을 위한 핵심 기술을 다루며, 컴퓨터 비전과 자율 제어 시스템의 통합을 목표로 합니다.

---

## 🛠️ 사용 기술 (Tech Stack)

* **언어 (Language):** Python 3.9
* **핵심 라이브러리 (Core Libraries):**
    * OpenCV: 실시간 영상 처리 및 착륙 마커 인식
    * DroneKit: MAVLink 프로토콜 기반 드론 통신 및 제어
    * NumPy: 위치 및 자세 데이터 등 행렬 연산
    * Matplotlib: PID 제어 파라미터 튜닝 및 결과 시각화
* **시뮬레이션 환경 (Simulation):**
    * ArduPilot SITL (Software In The Loop)

---

## ⚙️ 환경 설정 (Environment Setup)

본 프로젝트는 경희대학교 GPU 서버 (SERAPH) 환경에서 개발되었습니다.

1.  **Conda 가상환경 생성 및 활성화:**
    ```bash
    # 'drone_project' 이름의 Python 3.9 가상환경 생성
    conda create -n drone_project python=3.9 -y

    # 생성된 가상환경 활성화
    conda activate drone_project
    ```

2.  **필수 라이브러리 설치:**
    ```bash
    # OpenCV 설치 (conda-forge 채널 사용)
    conda install -c conda-forge opencv -y

    # 나머지 라이브러리 설치
    pip install dronekit dronekit-sitl numpy matplotlib
    ```

3.  **ArduPilot SITL (가상 드론) 설치:**
    ```bash
    # ArduPilot 소스 코드 복제
    cd ~
    git clone [https://github.com/ArduPilot/ardupilot.git](https://github.com/ArduPilot/ardupilot.git)

    # SITL 빌드 환경 설정
    cd ardupilot
    Tools/environment_install/install-prereqs-mac.sh # 또는 해당 OS에 맞는 스크립트 실행
    ```

---

## ▶️ 실행 방법 (How to Run)

1.  **가상 드론 시뮬레이터 실행:**
    * 새로운 터미널을 열고 아래 명령어를 실행하여 시뮬레이터를 시작합니다.
    ```bash
    cd ~/ardupilot/ArduCopter
    ../Tools/autotest/sim_vehicle.py --map --console
    ```

2.  **메인 제어 스크립트 실행:**
    * 프로젝트 코드가 있는 터미널에서 메인 스크립트를 실행합니다. (가상환경이 활성화된 상태여야 합니다: `(drone_project)`)
    ```bash
    python main.py
    ```

---

## 챌린지 및 해결 과정 (Challenges & Solutions)

* **문제 1: PID 제어 값 튜닝의 어려움**
    * **내용:** 초기 PID 제어 값으로는 드론이 목표 지점 주변에서 심하게 진동하거나(Overshoot), 목표에 한참 못 미치는(Undershoot) 현상이 발생했습니다.
    * **해결:** 드론의 오차 값과 제어 출력 값을 실시간으로 Matplotlib을 이용해 그래프로 시각화했습니다. 그래프를 분석하며 P, I, D 각 파라미터가 시스템에 미치는 영향을 데이터 기반으로 파악하여 안정적인 제어 값을 찾아낼 수 있었습니다.

* **문제 2: ...**
    * **내용:** (예: 조명 변화에 따른 마커 인식률 저하 문제)
    * **해결:** (예: OpenCV의 이미지 전처리 기법(Thresholding, CLAHE 등)을 적용하여...)

---

## 🚀 향후 과제 (Future Work)

* **마커리스(Marker-less) 착륙 시스템:** ArUco 마커 대신, 딥러닝 객체 탐지 모델(YOLO 등)을 이용해 특정 지형지물(헬기 착륙장의 'H' 마크 등)을 직접 인식하여 착륙하는 기능으로 확장.
* **안전 장치 (Fail-safe) 강화:** 마커 인식에 실패했을 경우, 자동으로 이륙 지점으로 복귀(RTL)하거나 안전한 고도에서 호버링하는 로직 추가.

---

## 📄 라이선스 (License)

본 프로젝트는 [MIT License](LICENSE)를 따릅니다.
