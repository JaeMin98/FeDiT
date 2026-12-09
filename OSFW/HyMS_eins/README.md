# HYMS
5)이종 단일 디지털 트윈 간 시간과 공간의 연속성 제공 시뮬레이션 기술 개발

### Recommended system
* Windows 10 이상, Visual Studio 2019 (V142)

### install 
* Python 3.10.8 이상
* docker-compose up -d

### Get started 
    CreateAtomdll_Samples 
    * 저작 도구에서 사용하는 원자 모델 개발 프로젝트.
    
    atomic_model_manager 
    * 원자 모델 등록
      1. 만들어진 원자모델 파일(.Dll, .py)을 projects 안에 프로젝트 명 폴더로 이동
      2. atomic_model_manager.exe 실행 -> update 커멘드 입력
      3. 원자모델의 정상 실행으로 등록 완료 확인
    * 원자 모델 실행기
      
    fDTSimServer 
    * 하이브리드 시뮬레이션 엔진 서버

### Use HYMS 
  * 모델 조합기 사용을 위해 도커 컨테이너 실행  
  * 시뮬레이션을 위해 서버에 다음 프로그램 실행  
      fDTSimServer.exe  
      atomic_model_manager.exe  
  * 모델 조합기를 매뉴얼에 따라 이용

# License
Copyright 2024-2026 EinsS&C

문의: EinsS&C 연구소 (shin2632@einssnc.co.kr)

* 이 폴더(OSFW/HyMS_eins)의 소스코드는 [Apache License 2.0](LICENSE)을 따릅니다. 저작권 표시는 [NOTICE](NOTICE)를 참고하세요.
* 포함된 제3자 오픈소스의 저작권 표시와 라이선스 전문은 [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)에 있습니다.
* 지도 데이터(`sim_engine/projects/route_sim/guryongpo.net.xml`)는 ODbL 1.0을 따릅니다 ([DATA_LICENSE.txt](sim_engine/projects/route_sim/DATA_LICENSE.txt)).

# Funding
This work was supported by Institute of Information & communications Technology Planning & Evaluation (IITP) grant funded
by the Korea government (MSIT) (No.2022-0-00431, Development of open service platform and creation technology of federated intelligent digital twin, 100%).
