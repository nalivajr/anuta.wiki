### Краткий обзор
`Anuta` предоставляет адаптеры, которые уже реализуют шаблон `View Holder`. Они чем-то напоминают `RecyclerView`, но более простые в использовании.

### Настройка
Для того, чтобы использовать адаптер необходимо создать класс-наследник `AnutaAbstractAdapter` и реализовать методы: 
* `getViewTypeCount()` - количество различных типов виджетов 
* `getItemViewType(int position)` - тип элемента в указанной позиции
* `getLayoutIdForItem(int viewType)` - предосталяет идентификатор ресурса разметки, для указанного типа виждета
* `bindView(View view, int itemLayoutId, Integer viewId, T item)` - заполняет `view`, указанную в файле разметки виджета с идентификатором `itemLayoutId` необходимыми данными из объекта `item`

Адаптер автоматические создает `holder` для каждого виджета. Он также может работать с различными типами виджетов.
На самом деле `holder` это `Map<Integer, View>`, которая создается автоматически или извлекается уже существующая, когда необходимо заполнить виджет данными.

Чтобы создать экземпляр адаптера, необходимо передать `Map<Integer, List<Integer>>`, где _клчю_ - это идетификатор ресурсного файла разметки виджета, который будет представлять элементы, а _значение_ - спискок идентификаторов, которые будут представлять отдельную информацию о некотором свойстве элемента в адаптере. Чтобы создать такую `Map` можно также воспользоваться `Anuta.adapterTools.buildIdsMap(Context, int ... layoutIds)`

### Example
    // Adapter implementation
    public class SampleAnutaAdapter extends AnutaAbstractAdapter<Person> {
    
        private Context context;
    
        public SampleAnutaAdapter(Context context, List<Person> items, Map<Integer, List<Integer>> layoutIdToSubViewsIdsMap) {
            super(context, items, layoutIdToSubViewsIdsMap);
            this.context = context;
        }
    
        @Override
        protected int getLayoutIdForItem(int viewType) {
            if (viewType == 0) {
                return R.layout.anuta_adapter_item_left;
            } else {
                return R.layout.anuta_adapter_item_right;
            }
        }
    
        @Override
        public int getItemViewType(int position) {
            return position % 2;
        }
    
        @Override
        public int getViewTypeCount() {
            return 2;
        }
    
        @Override
        protected void bindView(View view, int itemLayoutId, Integer viewId, Person item) {
            switch (itemLayoutId) {
                case R.layout.anuta_adapter_item_right:
                    switch (viewId) {
                        case R.id.iv_photo_img:
                            ((ImageView)view).setImageDrawable(context.getResources().getDrawable(item.getPhotoId()));
                            break;
                        case R.id.tv_user_name:
                            ((TextView)view).setText(item.getName());
                            break;
                        case R.id.tv_user_lastName:
                            ((TextView)view).setText(item.getLastName());
                            break;
                    }
                    break;
                case R.layout.anuta_adapter_item_left:
                    switch (viewId) {
                        case R.id.iv_photo_img:
                            ((ImageView)view).setImageDrawable(context.getResources().getDrawable(item.getPhotoId()));
                            break;
                        case R.id.tv_user_name:
                            ((TextView)view).setText(item.getName());
                            break;
                        case R.id.tv_user_lastName:
                            ((TextView)view).setText(item.getLastName());
                            break;
                    }
            }
        }
    }

    @AutoActivity(layoutId = R.layout.ac_adatpter)
    public class AdapterSampleActivity extends Activity {
    
        @InnerView(R.id.lv_adapter_sample)
        private ListView listView;
    
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
    
            List<Person> personList = createTestDataList();
    
            Map<Integer, List<Integer>> subViewIds = Anuta.adapterTools.buildIdsMap(this, R.layout.anuta_adapter_item_left, R.layout.anuta_adapter_item_right);
            listView.setAdapter(new SampleAnutaAdapter(this, personList, subViewIds));
        }
    
        @NonNull
        private List<Person> createTestDataList() {
            List<Person> personList = new ArrayList();
            personList.add(new Person("user", "one", R.drawable.person));
            personList.add(new Person("user", "two", R.drawable.person));
            personList.add(new Person("user", "three", R.drawable.person));
            personList.add(new Person("user", "four", R.drawable.person));
            return personList;
        }
    }

### Адаптер, основанный на курсоре

Начиная с версии `v0.2.0` библиотека поддерживает итерирвание по сущностям из БД, что дает возможность использовать это в адаптерах.

Обычно, если необходимо отобразить список сущностей, разработчики используют `CursorAdapter`. Начиная с версии `v0.2.0` `Anuta` предоставляет свой адаптер, который может работать с `AnutaEntityCursor`. Это позволяет получить готовый объект и отобразить его свойства.

### DataBinder и DataProvider
`DataBinder` и `DataProvider` - это интерфейсы, которые могут быть использованы для построения варианта `AnutaAdapter`.

#### 1. DataBinder
`DataBinder` описывает метод, который описывает как отобразить объект в виджете. Этот метод предоставляет виджет, который будет отображать свойство объекта, его идентификатор, идентификатор виджета, который является родителем виджетов, отражающих свойства объекта, и сам объект.
#### 2. DataProvider
`DataProvider` - это некая абстракция, вариант некоторого источнка данных для элементов, которые должны быть отображены в списке. Эта абстракция позволяет сказать, сколько всего элементов, и получить доступ к элементу по позиции. `DataProvider` может быть основан на коллекции элементов (`java.util.Collection`), массиве элементов, `AnutaEntityCursor` или на основе `AnutaQuery`. Чтобы это сделать, можно использовать метод `Anuta.adapterTools.createProvider`.

Более того, используя `Anuta.adapterTools.buildAdapter` можно создать адаптер с применением `DataProvider` и `DataBinder`. Например
    
    AnutaQuery<SubSubItem> query = new BaseAnutaQueryBuilder<SubSubItem>(SubSubItem.class).buildFindAllQuery();
    DataBinder<SubSubItem> dataBinder = new DataBinder<SubSubItem>() {
        @Override
        public void bindView(View view, int itemLayoutId, Integer viewId, SubSubItem item) {
            if (viewId == R.id.tv_cursor_adapter_item_id) {
                ((TextView) view).setText(String.valueOf(item.getRowId()));
            }
            if (viewId == R.id.tv_cursor_adapter_item_data) {
                ((TextView) view).setText(String.valueOf(item.getSubSubItemData()));
            }
        }
    };
    AnutaAbstractAdapter<SubSubItem> adapter = Anuta.adapterTools.buildAdapter(this, dataBinder, R.layout.layout_anuta_cursor_adapter_item, query);
    listView.setAdapter(adapter);

Начиная с версии `v0.3.0`, адаптер, основанный на курсоре по элементам в БД, может автоматически запрашивать обновленные данные и оповещать главный поток через `onCursoRequerid()` и `notifyDatasetChanged` методы.

Однако, стоит отметить, что т.к. сущности а базе могут быть связанными, не рекомендуется использовать адаптер основанный на курсоре по сущностям имеющих зависимости, т.к. это может блокировать главный поток.