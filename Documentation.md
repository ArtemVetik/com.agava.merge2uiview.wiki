# Merge2UIView Documentation

# Для чего нужен

Пакет *com.agava.merge2uiview* использует API из *com.agava.merge2* и визуально отображает все механики в UI.

# Импорт

## Зависимости

У package есть 2 зависимости:

1. Кор - [https://github.com/ArtemVetik/com.agava.merge2](https://github.com/ArtemVetik/com.agava.merge2)
2. Сериализация объекта в строку - [https://github.com/mdlka/com.yellowsquad.assetpath](https://github.com/mdlka/com.yellowsquad.assetpath)

## Установка через Package Manager

[Как устанавливать](https://github.com/ArtemVetik/com.agava.merge2uiview#installation)

# Примеры

В окне package manager найдите “Samples” и нажмите кнопку Import, после чего пример использования пакета будет загружен.

В папке Scenes находится демонстрационная сцена.

**Примечание:** если у Вас в проекте присутствует DOTween и для него создан файл AssemblyDefinition с названием DOTween.Modules, то все демонстрационные анимации могут быть проиграны с использованием DOTween. Для использования DOTween необходимо зайти в настройки проекта и добавить в графу Scripting Define Symbols значение `USE_DOTWEEN`  . После перекомпиляции проекта анимации будут изменены.

# Как пользоваться:

## 1. Главный компонент - **MergeRoot**

Для работы игры необходимо добавить на сцену компонент MergeRoot. В нем инициализируется вся механика.

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230012724-d95be2d1-1d90-4d85-97ad-91ebeff20f5c.png" width="300"></p>

Пойдем по порядку.

**PrefsSaveKey** - строковой ключ, загружается и сохраняется доска. Сохранение и загрузка происходят с помощью PlayerPrefs.

- **Prefabs**
    
    **CellTemplate** - префаб ячейки с компонентом BoardCell. Каждая ячейка ставится в соответствие с позицией на доске.
    
    **ItemTemplate** - префаб предмета с компонентом ItemPresenter. Болванка в которой отображается иконка предмета.
    
    **ItemProduceInfoView** - префаб панели, которая выводит информацию о предмете. Для создания необходимо создать класс и унаследовать ItemProduceInfoView.
    
    **SelectViews** - список префабов, которые спавнятся на старте и следят за изменением выбранного предмета на доске. Для создания необходимо создать класс и унаследовать SelectView. В примере из пакета было создано два компонента: SelectedFrameView - для отображения рамки над выбранным предметом на доске, и SelectedItemView - для отображения панели информации о предмете.
    
- **Board**
    
    **CellGrid** - настроенный GridLayoutGroup
    
    <p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011021-d9decee6-14f9-4ea0-95b1-d66398aede6a.png" width="300"></p>
 
    CellSize и Constraint настраиваются в MergeRoot, остальное можно менять по усмотрению
    
    **BoardSetup** - основные настройки доски. Подробнее в пункте 3.1.
    

**Animations** - абстрактные фабрики анимаций. Подробнее в пункте 4.

**GameRules** - правила клика на предметы. Подробнее в пункте 2.2.

**ClickExceptionView** - класс для обработки исключений, возникающих в момент клика.

## 2. Настройка предметов

### 2.1 Добавление предметов

**Создание списка:**

Для начала надо создать ItemList. Для этого в верхнем меню выберите Merge2View → ItemList. В Assets/Resources/ будет создана папка Merge2View, а в ней файл ItemList. В случае, если этот файл уже создан, то при нажатии на эту кнопку вас перекинет на этот файл.

ItemList может быть только 1 на всю игру, то есть все предметы указываются в одном месте. Этот файл можно перемещать только вместе с папками Resources/Merge2View. В ином случае файл не будет найден.

---

**Наполнение списка:**

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011145-64ad5503-f63e-4ea5-a615-c770c82e7657.png" width="400"></p>

При добавление элемента списка нужно указать ид предмета, а также иконки в соответствии с уровнями предмета. Количество иконок задает максимальный уровень предмета.

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011159-d5762577-94f4-4b27-888d-ab8b8fcaef1d.png" width="400"></p>

На самом деле в полях вместо спрайтов сериализуется путь к спрайтам, поэтому, чтобы получить иконку в дальнейшем нам нужно загрузить её из ресурсов, используя строку пути.

---

**Уровни предметов:**

Количество иконок задает не только максимальный уровень предмета, но и ставит иконку в соответствие к уровню. При этом минимальный уровень предмета - 0.

---

**Апи:**

- **ItemId**
    
    **ItemId** - это атрибут, который используется для того, чтобы получить id предмета в коде. При этом тип поля должен быть string. В инспекторе поле будет отображаться как выпадающий список, который содержит все ид предметов из ItemList. **Находится в Merge2UIView.Runtime**.
    
    Пример:
    
    `[SerializeField, ItemId] private string _item;`
    
    <p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011213-535f53e8-4092-4c34-9b8d-95849d5bd884.png" width="400"></p>

- **ItemListResources**
    
    **ItemListResources** - это класс, который предоставляет метод Load. С помощью этого метода можно загрузить ItemList из ресурсов в коде, а не перетаскивать SO в инспекторе. **Находится в Merge2UIView.Runtime.**
    
    Пример:
    
    `ItemList itemList = new ItemListResource().Load();`
    
- **AssetPath**
    
    **AssetPath** - это атрибут, который сериализует объект в путь к этому объекту. Этот атрибут используется в ItemList для получения путей к иконкам. Но можно использовать и в других местах, чтобы удобно подгружать объекты из ресурсов. Важно, чтобы тип поля, к которому применяется атрибут был string. **Находится в AssetPath.Runtime.**
    
    Пример:
    
    `[SerializeField, AssetPath(typeof(Sprite))] private string _icon;`
    
    <p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011267-d3f11d40-b790-425c-b228-3c8061f90831.png" width="400"></p>

- **ResourcesPath**
    
    **ResourcesPath** - это класс, который переводит путь проекта в путь ресурсов. Используется, чтобы загрузить файл из ресурсов по пути, предоставленным атрибутом AssetPath. **Находится в AssetPath.Runtime.**
    
    На примере, так выглядит изначальный путь предоставленный AssetPath
    AssetPath - Assets/Source/Game/Resources/Items/Icon1.png 
    ResourcesPath переделывает в такой путь - Resources/Items/Icon1
    
    Пример:
    
    `string resourcesPath = new ResourcesPath(_itemPath).Value();`
    

### 2.2 Правила клика на предметы

Чтобы предмет мог выполнить какое-либо действие при клике на него нам надо задать эти действия в ClickRules. Чтобы его создать нажмите пкм в окне Project и выберите: Create → Merge2 → ClickRules.

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011316-9da63f5b-2524-4339-8d68-5e6b340878ae.png" width="400"></p>
![Untitled 6](https://user-images.githubusercontent.com/61596069/230011316-9da63f5b-2524-4339-8d68-5e6b340878ae.png)

При создании элемента в списке Items в ClickRules видим 3 поля.

**ID** - идентификатор предмета, для которого задаем правила

**ClickCommandFactory** - абстрактная фабрика команд клика. Подробнее ниже.

**ClickAnimationFactory** - абстрактная фабрика анимаций клика. Подробнее в пункте 2.3.

---

ClickCommandFactory при создании команды возвращает IClickCommand, который как-то влияет на доску в коре. 

По стандарту есть 3 ClickCommandFactory: **DeleteCommandFactory**, **ProducerCommandFactory**, **LimitedProducerCommandFactory**. Чтобы их создать нажмите пкм в окне Project и выберите: Create → Merge2 → ClickCommands → Нужную фабрику.

**DeleteCommandFactory** - создает команду, которая удаляет предмет.

**ProducerCommandFactory** - создает команду, которая спавнит определенные предметы, в зависимости от уровня предмета.

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011355-9b63f9a6-d738-4dff-a2dc-3fc0b70fb7ae.png" width="400"></p>

Каждый элемент в списке ProduceItems означает уровень предмета, который спавнит предметы внутри элемента. Другими словами предметы из Element 0 будут спавнится на 0 уровне предмета; предметы из Element 1 будут спавнится на 1 уровне предмета и тд.

Внутри элемента списка ProduceItems есть второй список Items, который содержит предметы. Предметы для спавна из ElementX/Items выбираются рандомно.

**LimitedProducerCommandFactory** - создает команду, похожую на ту, что создает ProducerCommandFactory. Но при достижении лимита выполнения (после “лимит” количества выполнений команды) удаляет предмет.

---

Чтобы добавить свою ClickCommandFactory надо:

1. Если нет подходящей готовой команды в Merge2.Runtime. Создать класс, который имплементирует интерфейс из assembly Merge2.Runtime `IClickCommand`
2. Создать класс, который наследует абстрактный класс из assebly Merge2UIView.Runtime `ClickCommandFactory`
- Пример из Merge2UIView
    
    ```csharp
    [CreateAssetMenu(menuName = "Merge2/ClickCommands/LimitedProducerCommand", fileName = "LimitedProducerCommand", order = 56)]
    internal class LimitedProducerCommandFactory : ProducerCommandFactory
    {
        [SerializeField, Min(1)] private int _limit = 1;
    
        public override IClickCommand Create(IBoard board)
        {
            return new CommandQueue(new[]
            {
                base.Create(board),
                new LimitCommand(_limit, board, new DeleteCommand(board)),
            });
        }
    }
    ```
    

### 2.3 Анимация клика предметов

В ClickRules есть второе поле **ClickAnimationFactory.** Этот класс создает `IClickAnimation`, который вызывается при клике на предмет. В Merge2UIView.Runtime нет стандартных анимаций, но можно взять анимации из Merge2UIView.Samples.

---

 Чтобы добавить свою ClickAnimationFactory надо:

1.  Создать класс, который имплементирует интерфейс из assembly Merge2UIView.Runtime `IClickAnimation`
2. Создать класс, который наследует абстрактный класс из assebly Merge2UIView.Runtime `ClickAnimationFactory`
- Пример из Merge2UIView.Samples
    
    ```csharp
    [CreateAssetMenu(menuName = "Merge2/ClickAnimations/PunchAnimation", fileName = "PunchAnimation", order = 56)]
    public class PunchClickAnimationFactory : ClickAnimationFactory
    {
        [SerializeField] private float _punchScale;
        [SerializeField] private float _duration;
    
        public override IClickAnimation Create()
        {
            return new PunchClickAnimation(_punchScale, _duration);
        }
    
        public class PunchClickAnimation : IClickAnimation
        {
            private readonly float _punchScale;
            private readonly float _duration;
    
            public PunchClickAnimation(float punchScale, float duration)
            {
                _punchScale = punchScale;
                _duration = duration;
            }
    
            public void Play(ItemPresenter item)
            {
                item.transform.DOComplete();
                item.transform.DOPunchScale(Vector3.one * _punchScale, _duration);
            }
        }
    }
    ```
    

## 3. Настройка доски

### 3.1 BoardSetupFactory

Класс в котором полностью настраивается доска игры. Чтобы создать нажмите пкм в окне Project и выберите: Create → Merge2 → BoardPresenter → SetupBoardFactory.

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011445-37a56a6e-529c-49af-9bf2-81a776810c54.png" width="500"></p>

**ShapeFactory** - абстрактная фабрика формы доски. Подробнее в пункте 3.2.

**ContourAlgorithmFactory** - абстрактная фабрика алгоритмов вычисления контурных позиций. Подробнее в пункте 3.3.

**Preview Window** - эта кнопка открывает окно настройки доски по умолчанию. В этом окне можно настроить какие позиции будут сразу открыты, а так же наполнить доску предметами.

- **Цвета ячеек**
    
    **белая** - открытая позиция; 
    
    **желтая** - контурная позиция.
    
    **серая** - закрытая позиция; 
    

На каждой ячейке написано к какой координате она ставится в соответствие.

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011476-e940cce8-2458-4d58-88e6-92da5f1171fc.png" width="500"></p>

При клике на Preview Window появится еще 3 кнопки. Эти кнопки отвечают за режим редактирования в отрывшемся окне.

1. **SwitchCellStateMode** - режим выбранный по умолчанию. В этом режиме при клике на ячейку она откроется, если была закрыта и закроется, если была открыта.
2. **AddItemMode** - при выборе этого режима появится еще 2 поля

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011509-9bdc5d66-5c53-4991-aac9-bb5f9157ed4c.png" width="500"></p>

**AddItemId** - ид добавляемого предмета.

**AddItemLevel** - уровень добавляемого предмета

В этом режиме при клике на ячейку в ней появится предмет с выбранным ид и уровнем.

1. **RemoveItemMode** - в этом режиме при клике на ячейку удаляется предмет, который в ней находится

### 3.2 Форма доски

Есть 2 стандартные формы: **RectShape** (прямоугольная форма) и **ArbitaryShape** (произвольная форма).

Чтобы создать форму нажмите пкм в окне Project и выберите: Create → Merge2 → BoardPresenter → ShapeFactory → RectShapeFactory/ArbitaryShapeFactory.

---

**Настройка RectShapeFactory**

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011550-43ca4333-9e70-484a-8bbf-3d7f49c08140.png" width="500"></p>

У **RectShapeFactory** есть 2 поля. **Width** - ширина доски, **Height** - высота доски. По этим параметрам создается прямоугольная доска с шириной и высотой указанной в этих полях.

---

**Настройка ArbitaryShapeFactory**

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011592-12ad9995-f8f0-43cd-9412-b59c2ed6da07.png" width="500"></p>

При клике на **Open editor** открывается окно редактирования формы.

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011618-bf4d1218-d70e-4142-bd77-503220eb68bc.png" width="300"></p>

**Width** - количество ячеек по горизонтали

**Height** - количество ячеек по вертикале

**Scaling** - размер ячеек

При клике на ячейку мы добавляем её в форму, если её нет в форме и удаляем из формы, если она уже есть в форме. В ячейке написана координата, к которой она ставится в соответствие.

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230013192-9558bd7d-b79d-4eb0-afc9-4b0158eb2b65.png" width="500"></p>

---

Чтобы добавить свою форму надо: 

1. Создать класс, который имплементирует интерфейс из assembly Merge2.Runtime `IShape`
2. Создать класс, который наследует абстрактный класс из assebly Merge2UIView.Runtime `ScriptableShapeFactory`
- Пример из Merge2UIView
    
    ```csharp
    [CreateAssetMenu(menuName = "Merge2/BoardPresenter/ShapeFactory/RectShapeFactory", fileName = "RectShape", order = 56)]
    public sealed class RectShapeFactory : ScriptableShapeFactory
    {
        [SerializeField, Min(1)] private int _width;
        [SerializeField, Min(1)] private int _height;
            
        public override IShape Create()
        {
            return new RectShape(_width, _height);
        }
    }
    ```
    

### 3.3 Алгоритмы контурных позиций

Есть 1 стандартный алгоритм **RectContourAlgorithm**. Чтобы создать нажмите пкм в окне Project и выберите: Create → Merge2 → BoardPresenter → ContourAlgorithmFactory → RectContourAlgorithmFactory.

Этот алгоритм считает контурными позициями соседние (кроме угловых) открытой позиции. Проще показать: 

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011678-7db5e98b-e40c-46f9-b2a3-081492d2c777.png" width="200"></p>

Белая клетка - открытая позиция. Желтые клетки - контурные позиции. Серые клетки - закрытые позиции.

---

Чтобы добавить свой алгоритм надо: 

1. Создать класс, который имплементирует интерфейс из assembly Merge2.Runtime `IContourAlgorithm`
2. Создать класс, который наследует абстрактный класс из assebly Merge2UIView.Runtime `ScriptableContourAlgorithmFactory`
- Пример из Merge2UIView
    
    ```csharp
    [CreateAssetMenu(menuName = "Merge2/BoardPresenter/ContourAlgorithmFactory/RectContourAlgorithmFactory", fileName = "RectContourAlgorithmFactory", order = 56)]
    public sealed class RectContourAlgorithmFactory : ScriptableContourAlgorithmFactory
    {
        public override IContourAlgorithm Create()
        {
            return new RectContourAlgorithm();
        }
    }
    ```
    

## 4. Анимации на доске

В MergeRoot есть 3 еще не разобранных поля: 

**DragAnimationFactory** - абстрактная фабрика, которая создает `IDragAnimation`. Анимация перетаскивания предмета.

**MergeAnimationFactory** - абстрактная фабрика, которая создает `IMergeAnimation`. Анимация мерджа предметов.

**CellPullAnimationFactory** - абстрактная фабрика, которая создает `ICellPullAnimation`. Анимация притягивания предмета к ячейке. 

В Merge2UIView.Runtime нет стандартных анимаций, но можно взять анимации из Merge2UIView.Samples.

---

Чтобы добавить свою **DragAnimationFactory** надо: 

1. Создать класс, который имплементирует интерфейс из assembly Merge2UIView.Runtime `IDragAnimation`
2. Создать класс, который наследует абстрактный класс из assebly Merge2UIView.Runtime `DragAnimationFactory`
- Пример из Merge2UIView.Samples
    
    ```csharp
    [CreateAssetMenu(menuName = "Merge2/Input/DragAnimation/DefaultDragAnimation", fileName = "SampleDragAnimation", order = 56)]
    public class SampleDragAnimationFactory : DragAnimationFactory
    {
        [SerializeField] private float _duration;
        
        public override IDragAnimation Create()
        {
            return new DoTweenDragAnimation(_duration);
        }
    
        private class DoTweenDragAnimation : IDragAnimation
        {
            private readonly float _duration;
            private Canvas _parentCanvas;
    
            public DoTweenDragAnimation(float duration)
            {
                _duration = duration;
            }
    
            public void Drag(ItemPresenter item, Vector2 pointerPosition)
            {
                if (_parentCanvas == null)
                    _parentCanvas = item.GetComponentInParent<Canvas>();
    
                item.transform.SetParent(_parentCanvas.transform);
                item.transform.SetAsLastSibling();
                item.transform.DOMove(pointerPosition, _duration);
            }
        }
    }
    ```
    

---

Чтобы добавить свою **MergeAnimationFactory** надо: 

1. Создать класс, который имплементирует интерфейс из assembly Merge2UIView.Runtime `IMergeAnimation`
2. Создать класс, который наследует абстрактный класс из assebly Merge2UIView.Runtime `MergeAnimationFactory`
- Пример из Merge2UIView.Samples
    
    ```csharp
    [CreateAssetMenu(menuName = "Merge2/Input/MergeAnimation/DefaultMergeAnimation", fileName = "SampleMergeAnimation", order = 56)]
    public class SampleMergeAnimationFactory : MergeAnimationFactory
    {
        [SerializeField] private float _duration;
    
        public override IMergeAnimation Create()
        {
            return new DoTweenMergeAnimation(_duration);
        }
        
        private class DoTweenMergeAnimation : IMergeAnimation
        {
            private readonly float _duration;
    
            public DoTweenMergeAnimation(float duration)
            {
                _duration = duration;
            }
    
            public void Merge(ItemPresenter from, ItemPresenter to, Action onComplete)
            {
                from.transform.DOMove(to.transform.position, _duration)
                    .OnComplete(() =>
                    {
                        Destroy(from.gameObject);
                        Destroy(to.gameObject);
                        onComplete?.Invoke();
                    });
            }
        }
    }
    ```
    

---

Чтобы добавить свою **CellPullAnimationFactory** надо: 

1. Создать класс, который имплементирует интерфейс из assembly Merge2UIView.Runtime `ICellPullAnimation`
2. Создать класс, который наследует абстрактный класс из assebly Merge2UIView.Runtime `CellPullAnimationFactory`
- Пример из Merge2UIView.Samples
    
    ```csharp
    [CreateAssetMenu(menuName = "Merge2/Input/PullAnimation/DefaultPullAnimation", fileName = "SamplePullAnimation", order = 56)]
    public class SampleCellPullAnimationFactory : CellPullAnimationFactory
    {
        [SerializeField] private float _duration;
        
        public override ICellPullAnimation Create()
        {
            return new DoTweenCellPullAnimation(_duration);
        }
    
        private class DoTweenCellPullAnimation : ICellPullAnimation
        {
            private readonly float _duration;
    
            public DoTweenCellPullAnimation(float duration)
            {
                _duration = duration;
            }
    
            public void Pull(Transform item, Vector3 cellPosition, Action onComplete)
            {
                var parentCanvas = item.GetComponentInParent<Canvas>();
    
                if (parentCanvas)
                    item.transform.SetParent(parentCanvas.transform);
    
                item.transform.DOMove(cellPosition, _duration)
                    .OnComplete(() => onComplete?.Invoke());
            }
        }
    }
    ```
    

## 5. Система задач

Система задач позволяет создавать и добавлять в список задачи, которые необходимо выполнить игроку. После выполнения задачи все предметы, участвующие в задаче, удаляются с доски.

Для работы системы задач необходимо добавить на сцену компонент TaskListRoot.

<p align="center"><img src="https://user-images.githubusercontent.com/61596069/230011758-599fceb4-8e64-44a6-9015-a4102674822b.png" width="500"></p>

**SaveKey** - строковой ключ для сохранения списка задач в PlayerPrefs.

**MergeRootObject** - ссылка на компонент MergeRoot (п.1).

**ViewTemplate** - префаб для отображения задачи в UI.

**ViewContainer** - родительский Transform для всех ViewTemplate.