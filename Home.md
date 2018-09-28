# RecyclerView获取当前展示的ItemView和ViewHolder有3种方法：
## 1、使用ViewGroup的getChildCount和getChildAt方法，代码如下：
`int childCount = RecyclerView.getChildCount();`
        `for (int i = 0; i < childCount; i++) {`
            `View child = RecyclerView.getChildAt(i);`
            `RecyclerView.ViewHolder viewHolder = RecyclerView.getChildViewHolder(child);`
            `if (viewHolder != null && viewHolder instanceof MyItemView) {`
                `MyItemView itemView = (MyItemView) viewHolder;`
            `}`
        `}`  
## 2、在RecyclerView的Adapter里边监听onViewAttachedToWindow和onViewDetachedFromWindow：
List<ViewHolder> mViewHolderList = new ArrayList<ViewHolder>();
public void onViewAttachedToWindow(ViewHolder holder) {
    mViewHolderList.add(holder);
}
public void onViewDetachedFromWindow(ViewHolder holder) {
    mViewHolderList.remove(holder);
}
用一个List存储Attach到Window的holder，自己维护。
## 3、使用RecyclerView.LayoutManager来计算出firstVisibleItemPosition和lastVisibleItemPosition
`Pair<Integer, Integer> pair = RecyclerViewUtil.findVisibleItemPosition(RecyclerView);`
`if (pair.first >= 0 && pair.second > 0) {`
    `for (int i = pair.first; i <= pair.second; i++) {`
                `View child = RecyclerViewUtil.findViewByPosition(mLayoutManager, i);`
                `ViewHolder holder = RecyclerView.getChildViewHolder(child);`
            `}          `
`}        `

`public class RecyclerViewUtil {`

    `public static Pair<Integer, Integer> findVisibleItemPosition(RecyclerView recyclerView) {`
        `final RecyclerView.LayoutManager layoutManager = recyclerView.getLayoutManager();`
        `if (layoutManager == null) {`
            `return Pair.create(0, 0);`
        `}`
        `int firstVisibleItemPosition = 0, lastVisibleItemPosition = 0;`
        `if (layoutManager instanceof GridLayoutManager) {`
            `firstVisibleItemPosition = ((GridLayoutManager) layoutManager).findFirstVisibleItemPosition();`
            `lastVisibleItemPosition = ((GridLayoutManager) layoutManager).findLastVisibleItemPosition();`
        `} else if (layoutManager instanceof LinearLayoutManager) {`
            `firstVisibleItemPosition = ((LinearLayoutManager) layoutManager).findFirstVisibleItemPosition();`
            `lastVisibleItemPosition = ((LinearLayoutManager) layoutManager).findLastVisibleItemPosition();`
        `} else if (layoutManager instanceof StaggeredGridLayoutManager) {`
            `StaggeredGridLayoutManager staggeredGridLayoutManager = (StaggeredGridLayoutManager) layoutManager;`

            `int[] mFirstPositions = new int[staggeredGridLayoutManager.getSpanCount()];`
            `staggeredGridLayoutManager.findFirstVisibleItemPositions(mFirstPositions);`
            `firstVisibleItemPosition = findMin(mFirstPositions);`

            `int[] mLastPositions = new int[staggeredGridLayoutManager.getSpanCount()];`
            `staggeredGridLayoutManager.findLastVisibleItemPositions(mLastPositions);`
            `lastVisibleItemPosition = findMax(mLastPositions);`
        `}`
        `return Pair.create(firstVisibleItemPosition, lastVisibleItemPosition);`
    `}`

    `public static View findViewByPosition(RecyclerView.LayoutManager layoutManager, int position) {`
        `return layoutManager.findViewByPosition(position);`
    `}`

    `private static int findMin(int[] firstPositions) {`
        `int min = firstPositions[0];`
        `for (int value : firstPositions) {`
            `if (value < min) {`
                `min = value;`
            `}`
        `}`
        `return min;`
    `}`

    `private static int findMax(int[] lastPositions) {`
        `int max = lastPositions[0];`
        `for (int value : lastPositions) {`
            `if (value > max) {`
                `max = value;`
            `}`
        `}`
        `return max;`
    `}`
`}`