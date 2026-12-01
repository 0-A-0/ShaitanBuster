# ShaitanBuster 🩸
Мясной 2.5D шутер на native Android.  
Доступен по [ссылке](https://www.rustore.ru/catalog/app/com.arthur.shaitanbuster).
## Стек
Kotlin, Jetpack Compose, Kotlin Coroutines, Flow, Room, Datastore, SoundPool, MediaPlayer.
## Скриншоты
<p align="center">
  <img src="https://github.com/user-attachments/assets/b33e0ef3-648c-4bdd-a40f-9aa151422f74" width="18%" />
  <img src="https://github.com/user-attachments/assets/a207129f-479f-4d51-9c36-06c7f063131b" width="18%" />
  <img src="https://github.com/user-attachments/assets/4d66b87c-6097-4ba9-812e-5e994fd4728b" width="18%" />
  <img src="https://github.com/user-attachments/assets/3504d1c2-3c17-4994-a1ce-caaf7d293a3e" width="18%" />
  <img src="https://github.com/user-attachments/assets/ef5eddb6-6b7e-440c-bfeb-4771cc026e11" width="18%" />
</p>

### 🏗 Архитектура движка
```mermaid
graph TD
    %% Слой Менеджера Времени
    TM["[ object TimeManager ]
    - isTimePaused: StateFlow&lt;Boolean&gt;
    - timeScale: StateFlow&lt;Float&gt; (Slow-mo)
    - delay(): обертка задержек корутин"]
    
    %% Потоки управления от TimeManager
    TM --> VSYNC["ОС: VSYNC"]
    TM --> SpawnCoroutine["[ Корутина спавна ]"]
    TM --> AudioCoroutine["[ Корутина аудио ]
    - Подписка на Level
    - Управление паузой и
    темпом фонового звука"]
    
    %% Цепочка отрисовки кадра
    VSYNC --> LE["LaunchedEffect"]
    LE --> VM["ViewModel"]
    VM --> GE
    
    %% Связь корутины спавна с движком
    SpawnCoroutine --> GE
    
    %% Внутренности GameEngine
    GE["[ GameEngine ]
    - update(): цикл по массивам объектов
    - Мутация данных (расчет координат, инкремент indexFrame)
    - Фильтрация памяти, проверка прогресса и позиции камеры
    - Y-Sorting (Псевдо-3D сортировка объектов перед рендером)"]
    
    %% Выходные триггеры движка
    GE --> FT["frameTick++"]
    GE --> TRG["trigger++ / trigger2++"]
    GE --> ST["State"]
    
    %% Слой Jetpack Compose
    subgraph JC ["Jetpack Compose"]
        CUI["[ Canvas UI ]
        инструкция из Render.kt"]
        COMP["[ Composable UI ]
        Анимация"]
        HUD["[ Игровой HUD ]"]
    end
    
    %% Связи триггеров с UI
    FT --> CUI
    TRG --> COMP
    ST --> HUD

    %% Стилизация блоков для красоты на GitHub
    classDef manager fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px;
    classDef engine fill:#efebe9,stroke:#795548,stroke-width:2px;
    classDef compose fill:#e8f5e9,stroke:#4caf50,stroke-width:2px;
    
    class TM,AudioCoroutine,SpawnCoroutine manager;
    class GE engine;
    class CUI,COMP,HUD,JC compose;
```
