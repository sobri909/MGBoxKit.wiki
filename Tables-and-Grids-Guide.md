**MGBoxKit** provides layout engines for tables and grids and two content providing APIs, one suitable for small tables and one suitable for large. The small table API is quick and easy to use and most suitable for static tables or dynamic tables with small data sets. For larger data sets it's most appropriate to use the dynamic API which supports box reuse and offscreen culling.

An example of a small table might be your app's settings view, with rows for changing various preferences, account management, etc. An example of a large table might be your app's main view that shows a long, dynamic list of items fetched from a server. Think something like Facebook's newsfeed or a Twitter stream.

The reason for two separate APIs should be recognisable to anyone who has tried to use `UITableView` for a small table and found it overly awkward and troublesome for something that should be simple and quick. For many tables you don't need all that API bloat, and it just gets in the way.

The large table API also attempts to be easier and less cumbersome than the `UITableView` / `UICollectionView` equivalents, though given the need for box reuse and offscreen culling, most of the same requirements exist and the concepts should feel familiar.

## Basics

All tables and grids require an [MGBox](MGBox) or [MGScrollView](MGScrollView) container and [MGLayoutBox](MGLayoutBox) content items (eg [MGBox](MGBox), [MGLine](MGLine)). Think of it as similar to creating a `UIScrollView` and adding subviews, with the main difference being that you add the content items to [boxes](-[MGLayoutBox boxes]) instead of to `subviews`.

### Scrollable Container

```objc
MGScrollView *scroller = [MGScrollView scrollerWithSize:self.view.size];
[self.view addSubview:scroller];
```

### Not Scrollable Container

```objc
MGBox *container = [MGBox boxWithSize:self.view.size];
[self.view addSubview:container];
```

## Small Table API

For small static tables and grids the easiest approach is to create and add box objects to a container's [boxes](-[MGLayoutBox boxes]) array, then call the container's [layout](-[MGLayoutBox layout]) or [layoutWithDuration:completion:](-[MGScrollView layoutWithDuration:completion:]) method.

### Add A Header Row

```objc
MGLine *header = [MGLine lineWithSize:(CGSize){320, 40}];
header.bottomBorderColor = UIColor.lightGrayColor;
header.padding = UIEdgeInsetsMake(0, 16, 0, 16);
header.leftItems = (id)@"This is a Heading";
[scroller.boxes addObject:header];
```

### Add Some Content Rows

```objc
for (int i = 0; i < 10; i++) {
    MGLine *row = MGLine lineWithSize:(CGSize){320, 40}];
    row.bottomBorderColor = UIColor.lightGrayColor;
    row.padding = UIEdgeInsetsMake(0, 16, 0, 16);
    row.leftItems = (id)[NSString stringWithFormat:@"Row Number %d", i];
    [scroller.boxes addObject:row];
}
```

### Layout With Animation

```objc
[scroller layoutWithDuration:0.3 completion:nil];
```

## Large Table API

For tables and grids of dynamic content you can use the same technique as for static content, or optionally use the `boxProvider` approach. The choice of which approach to use should be based on how large you expect the data set to be. For large data sets or memory heavy boxes (eg boxes with many subviews) you should use the boxProvider approach, which supports box reuse and offscreen culling. This is similar to the approaches taken by `UITableView` and `UICollectionView`. 
