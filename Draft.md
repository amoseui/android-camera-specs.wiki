# 앱의 목표 
Camera 1, Camera 2, CameraX API 를 통해 Camera 의 information 과 capability 를 보여준다. 

# 기술적 목표
- 100% Jetpack Compose
- Static/Dynamic Theme
- Multi-language
- Firebase

# 기본 기능
- Camera ID 별 기본 정보를 보여준다. 
  - getCameraIds
- CameraCharacteristics Key 에 대한 값을 나타내기 
  - 보여줄 데이터
    - key name, string name, apiLevel, value, developer page link
  - 검색 기능 
  - 즐겨찾기 기능
  - 간단히 보기
  - 전체 보기 
  - raw data 로 보기 
- Camera Extension 사용 가능 여부
- Camera1 API? 
  - getNumberOfCameras
  - getCameraInfo
  - getParameters
- CameraX API?  
