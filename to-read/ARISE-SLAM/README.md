[전체 목록](../../) / [읽어볼 논문](../)

# ARISE-SLAM

CMU VLN 챌린지의 실로봇 내비게이션 스택에 포함된 ROS 2 패키지 `arise_slam_mid360`의 참고 자료입니다.

- [챌린지 저장소](https://github.com/Yuxin916/CMU-VLN-Challenge-2026)
- [패키지 설명 및 의존성](https://github.com/Yuxin916/Navigation-Physical-Experiment/blob/81035e9e4190826b7458c711f08cb64f8f9e64ac/src/slam/arise_slam_mid360/package.xml)
- [구현 코드](https://github.com/Yuxin916/Navigation-Physical-Experiment/tree/81035e9e4190826b7458c711f08cb64f8f9e64ac/src/slam/arise_slam_mid360)

## 기반 논문

Ji Zhang, Sanjiv Singh. **LOAM: Lidar Odometry and Mapping in Real-time.** Robotics: Science and Systems, 2014.

[학회 페이지](https://www.roboticsproceedings.org/rss10/p07.html) · [공식 PDF](https://www.roboticsproceedings.org/rss10/p07.pdf)

## 코드에서 확인할 질문

센서 데이터를 받아 자세를 추정하는 과정과 지도를 갱신하는 과정은 어떤 주기로 실행되고, 두 과정 사이에는 어떤 정보가 오가는가?
