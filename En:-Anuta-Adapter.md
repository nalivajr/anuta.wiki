### Overview
Anuta provides a version of adapter, which implements View Holder pattern inside. It's similiar a bit to RecyclerView, but simplier to use.

### Usage
To use Anuta's adapter you need to extend `AnutaAbstractAdapter` class, which is generic, and implement next methids:
* `getViewTypeCount()` - amount of different types of view in adapter
* `getItemViewType(int position)` - the type of item on the given position
* `getLayoutIdForItem(int viewType)` - returns the id of layout resource by the given view type
* `bindView(View view, int itemLayoutId, Integer viewId, T item)` - fills `view`, which is declared in layout file with id `itemLayoutId` with the appropriate data from `item` object

Adapter automatically creates holders for views and creates views. Adapter can work with different types of views. View Holder pattern is a `Map<Integer, View>`. Adapter automatically creates map (or extract existent) one and asks your code to bind correct data to sub views.

To create an instence of adapater, you need to pass a `Map<Integer, List<Integer>>`, where key is the id of resource layout, which will be used to present items, and List<Integer> is the list of ids of the inner components for layout with the given key. To create such map you may use `Anuta.adapterTools.buildIdsMap(Context, int ... layoutIds)`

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

### Cursor-based adapter
In Anuta release v0.2.0 Cursor-like entity iteration feature was implemented, which gives an ability to use it in adapters.

Usually, if set of items, which are stored in database need to be shown as list on UI, developers use `CursorAdapter`. Since release v0.2.0 Anuta provides custom adapters, which can work with `AnutaEntityCursor`. It allows to recevice already build object, and bind it to view.

### DataBinder and DataProvider
`DataBinder` and `DataProvider` are interfaces, which can be used for building your own `AnutaAdapter`.
#### 1. DataBinder
`DataBinder` declare a method, which is used to bind object to a view. This method provides you the widget to bind data, the id of this widget, id of layout, which is the view, which is used to represent item in `ListView` and final argument is the object, to be bind into view
#### 2. DataProvider
`DataProvider` is an abstraction, some kind of datasource for items to be represented in `ListView`. It allows to get amount of items and access item on position. `DataProvider` can be used based on `Collection` of items, array of items, on `AnutaEntityCursor` or based on `AnutaQuery`. To do this, you may use `Anuta.adapterTools.createProvider` methods.

Moreover, using `Anuta.adapterTools.buildAdapter` you may create adapter using `DataProvider` and `DataBinder`. Here the example
    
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

Since version v0.3.0 Anuta's Cursor-based adapter automatically re-queries updated data and notifies UI thread via `onCursoRequerid()` method and `notifyDatasetChanged`.

One more important thing is that starting from v0.3.0 database entities may have related entities and collections, so it's not recomended to use Cursor-based adapter for such entities as it may suspend UI thread.