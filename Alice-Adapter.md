### Overview
Alice provides a version of adapter, which implements View Holder pattern inside. It's similiar a bit to RecyclerView, but simplier to use.

### Usage
To use Alice's adapter you need to extend AliceAbstractAdapter class, which is generic, and implement next methids:
* `getViewTypeCount()` - amount of different types of view in adapter
* `getItemViewType(int position)` - the type of item on the given position
* `getLayoutIdForItem(int viewType)` - returns the id of layout resource by the given view type
* `bindView(View view, int itemLayoutId, Integer viewId, T item)` - fills `view`, which is declared in layout file with id `itemLayoutId` with the appropriate data from `item` object

Adapter automatically creates holders for views and creates views. Adapter can work with different types of views. View Holder pattern is a `Map<Integer, View>`. Adapter automatically creates map (or extract existent) one and asks your code to bind correct data to sub views.

To create an instence of adapater, you need to pass a `Map<Integer, List<Integer>>`, where key is the id of resource layout, which will be used to present items, and List<Integer> is the list of ids of the inner components for layout with the given key. To create such map you may use `Alice.adapterTools.buildIdsMap(Context, int ... layoutIds)`

### Example
    // Adapter implementation
    public class SampleAliceAdapter extends AliceAbstractAdapter<Person> {
    
        private Context context;
    
        public SampleAliceAdapter(Context context, List<Person> items, Map<Integer, List<Integer>> layoutIdToSubViewsIdsMap) {
            super(context, items, layoutIdToSubViewsIdsMap);
            this.context = context;
        }
    
        @Override
        protected int getLayoutIdForItem(int viewType) {
            if (viewType == 0) {
                return R.layout.alice_adapter_item_left;
            } else {
                return R.layout.alice_adapter_item_right;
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
                case R.layout.alice_adapter_item_right:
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
                case R.layout.alice_adapter_item_left:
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
    
            Map<Integer, List<Integer>> subViewIds = Alice.adapterTools.buildIdsMap(this, R.layout.alice_adapter_item_left, R.layout.alice_adapter_item_right);
            listView.setAdapter(new SampleAliceAdapter(this, personList, subViewIds));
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

### Future plans
Rignt now only adapters for collection of items are supported. In future we are going to add an adapter, which will extend it to support stream-like item's adapter (like `CursorAdapter`)