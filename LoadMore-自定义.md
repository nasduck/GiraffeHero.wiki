自定义 LoadMore 需要继承 `LoadMoreView`, 并提供对应的 Layout Id 以及以下三种情况的 View Id:

* 正在加载
* 加载失败
* 无更多数据

```java
public class CustomLoadMoreView extends LoadMoreView {

    @Override
    public int getLayoutId() {
        return R.layout.layout_load_more_custom; // loadmore layout
    }

    @Override
    protected int getLoadingViewId() {
        return R.id.loading; // 正在加载 
    }

    @Override
    protected int getLoadFailViewId() {
        return R.id.load_fail; // 加载失败
    }

    @Override
    protected int getLoadEndViewId() {
        return R.id.load_end; // 无更多数据
    }
}
```

由于 LoadMoreView 是根据不同情况显示/隐藏子 View 的形式实现的, 所以请参考以下格式创建 LoadMoreView:

> 以下为默认 LoadMoreView 的 layout

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="40dp">

    <!-- 正在加载 -->
    <LinearLayout
        android:id="@+id/loading"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:gravity="center"
        android:orientation="horizontal">

        <ProgressBar
            android:id="@+id/loading_progress"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            style="?android:attr/progressBarStyleSmall"
            android:layout_marginRight="8dp"/>

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textColor="@android:color/black"
            android:textSize="14sp"
            android:text="Loading..."/>

    </LinearLayout>

    <!-- 加载失败 -->
    <FrameLayout
        android:id="@+id/load_fail"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:visibility="gone">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:text="Loading fail, click to retry"/>

    </FrameLayout>

    <!-- 无更多数据 -->
    <FrameLayout
        android:id="@+id/load_end"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:visibility="gone">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_gravity="center"
            android:text="No more data"
            android:textColor="@android:color/darker_gray"/>

    </FrameLayout>
</FrameLayout>
```

最后在 Adapte 中设置即可:

```java
mAdapter.setLoadMoreView(new CustomLoadMoreView());
```