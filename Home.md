# 2020학년도 2학기 - 3D 게임 아키텍처 응용 강의
> ## 강의자료
* [Notion::3D게임아키텍처응용](https://www.notion.so/3D-298515bc557148d5b2a98d0b34190f08)


> ## 과제
* **[6주차](https://github.com/LZenos/2020-2_3DGameArchitectureApplication/releases/tag/6%EC%A3%BC%EC%B0%A8_%EA%B3%BC%EC%A0%9C)**
  * 이전에 작성한 코드에서 Object 클래스를 `RenderableObject`와 `Non-RenderableObject`로 구체화  
  * 위 클래스를 상속받는 객체들(Cube, Sphere 또는 Camera 등)에 대한 클래스를 추가  
  * 공통된 기능을 하는 함수(메모리 해제 등)를 인터페이스 형식으로 묶음  
  * 변화된 클래스 구조에 대한 다이어그램을 제작  

* **[7주차](https://github.com/LZenos/2020-2_3DGameArchitectureApplication/releases/tag/7%EC%A3%BC%EC%B0%A8_%EA%B3%BC%EC%A0%9C)**  
  * `Render()` 함수를 오브젝트마다 일일이 호출하지 말고, 한데 묶어서 한번에 호출할 수 있게 함  
    * 단 `IRenderer`는 사용하지 않음. 렌더링 할 객체는 이미 `RenderableObject`로 분류되어 있기 때문에 할 필요를 느끼지 못함  
  * 아무 일도 안 하는 `Non-RenderableObject`가 고유의 로직을 수행할 수 있도록 `Update()`를 추가하여 사용  
    * `Update()` 함수 또한 일일이 호출하지 않고, 한데 묶어서 한번에 호출할 수 있게 함. 다만 이는 렌더러에서 할 일은 아니라고 판단되므로 추후 수정 가능...  
    * 시각적으로 보여주기 위해 `Update()`를 통해 객체의 위치를 콘솔 창에 표시하고, 카메라의 좌표를 이동시킴  

* **[중간고사](https://github.com/LZenos/2020-2_3DGameArchitectureApplication/releases/tag/Middle_Test)**  
  * `Object`의 기능을 강화함  
    * 기존의 위치 이동 외에, 객체의 회전과 크기 변경을 구현  
    * `Object`끼리의 상속 구현. 한 `Object`가 다른 `Object`의 위치와 회전에 종속됨. 한 계층까지만 유효함  
    * 회전과 상속을 구현함에 따라 `Renderer`의 `Draw()` 함수 부분에서 다수의 행렬 및 빛 관련 코드에 시간을..과하게...쏟음  
  * 빛을 `Object`화 함  
    * 다른 `Object`와 마찬가지로 빛을 생성하고 활용 가능. 상기한 상속도 가능  
    * 아직 다수의 빛 렌더링이나 빛의 종류, 빛의 성질 수정은 구현되지 않음  
  * 대부분의 `Update` 기능을 제거  
    * 단순히 최적화 문제로... 이전에는 `RenderableObject`와 `Non-RenderableObject`가 각자 자신의 좌표를 콘솔 창에 계속 띄웠으나, 이로 인한 프레임 드랍이 심해 제거함  
    * 계속 회전해야 하는 `Sphere`에만 `Update` 구현(임시로 구현)  
  * `InputManager` 구현  
    * 입력을 처리하는 관리자를 추가함  
    * 현재는 좌, 우 입력만 받으므로 해당 입력만 구현됨  
    * 키를 눌렀을 때, 누르는 중, 뗐을 때의 호출 함수를 구현했으나, 키 입력 종류가 많아질 경우 코드가 길어질 것이므로 구조를 개선할 예정..  
  * `PlayerController` 추가  
    * 상기한 `InputManager`를 이용하여, 캐릭터로 등록한 `Object`의 조종을 담당함  
    * 현재는 간단하게 좌우로의 이동만을 구현함  
  * 다수의 모델 추가  
    * 화면 구성을 위한 모델과 텍스처를 추가함  
    * 용량이 비교적 큰 관계로 [여기에](https://drive.google.com/file/d/1_rlioA1Bk7MxDNdOp1J1rouu_jHe7Pg2/view?usp=sharing) 업로드함. 압축 파일의 Models, Textures 폴더는 프로젝트 파일과 같은 곳에 위치함  

* **[8주차](https://github.com/LZenos/2020-2_3DGameArchitectureApplication/releases/tag/8%EC%A3%BC%EC%B0%A8_%EA%B3%BC%EC%A0%9C)**  
  * 시간 연산을 통한 `Update()`, `Draw()`(Optional) FPS 고정 기능 추가  
    * 시간 연산 관련 기능을 전담으로 수행하는 `Time`객체를 추가  
      * 매 루프마다 `Tick()`을 호출하여 시간의 계산을 진행하고, 그에 따라 생성된 `deltaTime`을 다른 객체가 이용하는 방식으로 구성  
      * `Renderer` 객체와 `GameLogic` 객체에 중복되는 코드를 묶어서 관리한다면 유지보수가 용이할 것으로 판단되어, 상속을 이용하거나 객체 구조 자체를 변경하여 통합 관리할 수 있는 구조로 변경을 시도 중..  
    * `Renderer` 클래스의 `Update()` 관련 코드를 제거하고, `GameLogic` 클래스를 추가하여 `Update()` 기능을 관리하도록 함  
    * `Update()`와 `Draw()`의 초당 프레임수를 제한할 수 있게 함  
      * `Update()`의 경우 기본적으로 초당 60프레임으로 고정되어 있으며, 별도로 설정(`SetFrameRate()`) 가능  
      * `Draw()`의 경우 기본적으로 가변 프레임(제한 없음)으로 지정되어 있으나, 별도로도 설정(`SetLimitFrame()`) 가능  
  * 일부 코드 정리  
    * `InputManager`에서 `Renderer` 객체로부터 `window` 멤버를 직접 받아와 초기화하던 것을, `Renderer`에서 `window` 멤버의 초기화가 끝나면 `InputManager`에 공유해주는 방식으로 변경  
    * 나무 객체와 건물 객체의 수의 변경이 쉽도록 상수로 만들어 관리(나무 객체의 로딩이 너무 오래 걸리기에 테스트의 용이성을 위해 변경)  
    * SingleTon 패턴이 남용되고 있기에, 전역적인 접근이 필요 없는 `Renderer`와 `GameLogic` 등의 객체를 단일 인스턴스 보장이 가능한 일반 클래스로 변경하는 작업을 시도 중..  

* **[9주차](https://github.com/LZenos/2020-2_3DGameArchitectureApplication/releases/tag/9%EC%A3%BC%EC%B0%A8_%EA%B3%BC%EC%A0%9C)**  
  * ![Class Diagram](https://drive.google.com/file/d/1-8YqaCBuM9NaetQ2rF5Ot2K5cotLGt7X/view?usp=sharing)
  * 구조상 template를 구현  
    * `IUpdatable`의 형식을 수정하여 Init()과 Update() 순수 가상 함수를 포함하게 하였고, 이와 `ICleanUp` 추상 클래스를 상속받는 `Object` 클래스가 `Render()` 순수 가상 함수를 갖도록 하여 전체적으로 모든 오브젝트가 `Init()`, `Update()`, `Render()`, `ReleaseMemory()` 함수를 구현하도록 함  
    * 외부에서 `RenderableObject`의 `Render()` 함수가 호출되어 그리는 작업을 일괄적으로 처리하는 구조를 만들기 위해, 기존 `Renderer` 단일객체에서 `Object`의 Transform 정보를 조합하여 그리던 방식과 관련 데이터를 대부분 제거하였고, 각 `RenderableObject` 객체가 이 데이터들을 가지고 자기 자신을 그릴 수 있게 구성  
      * 단, 이 과정에서 빛과 카메라에 대한 데이터를 모든 그려지는 객체가 가지는 것은 비효율적이라 판단되어 해당 기능을 하는 함수를 별도로 구현하였으며, 이에 따라 부득이하게 `Renderer` 단일객체에서 `Render()` 함수 하나만을 호출하여 그리는 작업을 전부 처리하게끔 구현하지는 못 함  
    * 기존에는 수동으로 `Update()`할 객체와 `Render()`할 객체를 등록하였으나, 객체 생성 시 자동으로 자기 자신을 해당 함수 전담 단일 객체`(Renderer, GameLogic)`에 등록함  
    * 강의 예제와 같이, 헤더와 .cpp를 생성한 후 적절한 상위 클래스`(Renderable, Non-Renderable)`를 상속한 뒤 생성자와 `Update()`를 구현하고 `main`에서 해당 객체를 생성 하면 해당 객체가 게임에 추가된 것을 볼 수 있음. 현재 `SpinningSphere` 객체가 이에 해당  
  * `PlayerController` 객체는 기존에 매 루프마다 별도로 호출되어 키 입력을 받았으나, 객체의 수가 늘어날수록 루프문에 손을 대야 한다는 것이 껄끄러워 `IUpdatable` 추상 클래스를 상속받아 `Update()` 함수에서 입력을 처리하도록 수정  
  * 불필요한 파일 제거  
    * Sphere의 경우 자동으로 구를 생성하는 객체이므로 기존의 회전 코드와 별도의 모델 파일 경로를 받는 기능을 제거하고 헤더파일 하나로 통일  
    * Mesh의 경우 별다른 기능은 하지 않으나 구조의 일관성을 위해 유지  
    * NonRenderableObject의 경우 현재로써는 아무 작업도 하지 않기 때문에 cpp를 제거하고 헤더파일 하나로 통일  
  * 변수의 명칭에 혼동이 있을 수 있어 수정  
    * `Object`의 `_world...` 변수들이 실제로는 부모 객체에 대한 상대적인 값으로 사용되고 있었으며, 이를 수정  
    * `Render()`의 빛 연산 부분에서 비록 임시로 쓰이기는 하나 정확한 의미를 전달하기 위해 명칭 수정  
    * 빛 연산-셰이더 부분에서, 셰이더에서는 `LightPos_worldspace`로 `uniform`받고 있지만 실제로 넘겨주는 값은 해당 모델에 대한 상대적인 위치로 전달하고 있음. 하지만 상대적인 위치를 전달해야 정상적으로 작동하기 때문에 shader나 명칭에 문제가 있을 것으로 보고 손을 대는 중  