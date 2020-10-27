# 2020학년도 2학기 - 3D 게임 아키텍처 응용 강의
> ## 강의자료
* [Notion::3D게임아키텍처응용](https://www.notion.so/3D-298515bc557148d5b2a98d0b34190f08)


> ## 과제
* **[6주차](https://github.com/LZenos/2020-2_3DGameArchitectureApplication/releases/tag/6%EC%A3%BC%EC%B0%A8_%EA%B3%BC%EC%A0%9C)**
  * 이전에 작성한 코드에서 Object 클래스를 `RenderableObject`와 `Non-RenderableObject`로 구체화하였다.  
  * 위 클래스를 상속받는 객체들(Cube, Sphere 또는 Camera 등)에 대한 클래스를 추가하였다.  
  * 공통된 기능을 하는 함수(메모리 해제 등)를 인터페이스 형식으로 묶었다.  
  * 변화된 클래스 구조에 대한 다이어그램을 제작하였다.  

* **[7주차](https://github.com/LZenos/2020-2_3DGameArchitectureApplication/releases/tag/7%EC%A3%BC%EC%B0%A8_%EA%B3%BC%EC%A0%9C)**  
  * `Render()` 함수를 오브젝트마다 일일이 호출하지 말고, 한데 묶어서 한번에 호출할 수 있게 하였다.
    * 단 `IRenderer`는 사용하지 않음. 렌더링 할 객체는 이미 `RenderableObject`로 분류되어 있기 때문에 할 필요를 느끼지 못하였다.
  * 아무 일도 안 하는 `Non-RenderableObject`가 고유의 로직을 수행할 수 있도록 `Update()`를 추가하여 사용하게 하였다.  
    * `Update()` 함수 또한 일일이 호출하지 않고, 한데 묶어서 한번에 호출할 수 있게 하였다. 다만 이는 렌더러에서 할 일은 아니라고 판단되므로 추후 수정 가능...
    * 시각적으로 보여주기 위해 `Update()`를 통해 객체의 위치를 콘솔 창에 표시하고, 카메라의 좌표를 이동시켰다.

* **[중간고사](https://github.com/LZenos/2020-2_3DGameArchitectureApplication/releases/tag/Middle_Test)**
  * 제작 중