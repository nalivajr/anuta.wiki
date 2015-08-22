## Overview
View Injection tool may help developers to avoid writing 'findViewById' for each widget and casting it to appropriate type. Anuta will do it for you.

### Annotations
To use automatical view injection, Anuta provides four annotations:
* `@AutoActivity`
* `@AutoFragment`
* `@AutoView`
* `@InnerView`

First three annotations should be used for cooresponding Android component: Activiy, Fragment and View (or ViewGroup). They indicatiates, that this components contatins properties, which are annotated with @InnerView and should be injected. Also each of fires three annotations has property called 'recursive', which is false by default and can be used for automatical view injection in sub-widgets. E.g.:
    
    //CustomView
    @AutoView(layoutId = R.layout.custom_view)
    public class CustomView extends FrameLayout {
    
        @InnerView(R.id.tv_custom_view_cell_one)
        private TextView view1;
    
        @InnerView(R.id.tv_custom_view_cell_two)
        private TextView view2;
    
        public CustomView(Context context) {
            super(context);
        }
    
        public CustomView(Context context, AttributeSet attrs) {
            super(context, attrs);
        }
    
        public CustomView(Context context, AttributeSet attrs, int defStyleAttr) {
            super(context, attrs, defStyleAttr);
        }
    }

    //Activity with CustomView inside
    @AutoActivity(layoutId = R.layout.ac_main, recursive = true)
    public class SampleActivity extends Activity {
    
        @InnerView(R.id.tv_hello)
        protected TextView view;
    
        @InnerView(R.id.cv_test)
        protected CustomView customView;
    
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            Anuta.viewTools.setContentView(this);
            view.setText("This is text");
        }
    }

`@AutoActivity`'s property 'recursive' is set to true. So, when Anuta initializes `CustomView` property, it checks recursive property and automatically initializes customView's inner properties.

`@InnerView` annotation specidfies the id of the component, which should be injected.

### Triggering View Injection
Thew way of view injection in Anuta is similiar a bit to the way it does ButterKnife library. View's are injected using reflection. It seems to be a heavy operation, but you probably vill see no difference, if your view hierarchy is not very complex.
To trigger view injection you need to call 
* `Anuta.viewTools.setContentView` to initialize activity's inner views
* `Anuta.viewTools.createView` to initialize fragment's inner views
* `Anuta.viewTools.initView` to initialize custom view's inner views

Also you can manualy specify `recusrsive` strategy by passing it as a param for these methods.

### Automatical View Injection in Activities
The ability to receive callbacks of activity's lifecycle allows Anuta to start view injection process for automatically. To do this, your `Application` class should extend `AnutaApplication` or register callbacks

    @Override
    public void onCreate() {
        super.onCreate();
        registerActivityLifecycleCallbacks(new AnutaActivityLifecycleCallbacks());
    }