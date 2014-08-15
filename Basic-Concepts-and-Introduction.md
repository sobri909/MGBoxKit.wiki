## Introduction

**MGBoxKit** is a general purpose iOS toolkit designed to simplify the code required to lay out views and manage user interaction. For layout it provides positioning properties similar to those found in CSS, such as [margins]([MGLayoutBox margin]), [padding]([MGLayoutBox padding]), and [zIndex]([MGLayoutBox zIndex]). For interaction, events are handled through an extremely lightweight, blocks based API, somewhat similar to the event handling found in [jQuery](http://jquery.com). Where in **jQuery** you might assign a click handler with [click()](http://api.jquery.com/click/), in **MGBoxKit** the same is achieved by assigning a block to [onTap]([MGLayoutBox onTap]).

**MGBoxKit** also functions as a lightweight replacement for `UITableView` and `UICollectionView`, to allow rapid building, modifying, and animating of tables and grids with minimal code, easy customisation, and attractive default styling.

## CSS-like Layout Features

**MGBoxKit** provides CSS influenced extensions to the standard `UIKit` layout engine, such as [margins]([MGLayoutBox margin]), [padding]([MGLayoutBox padding]), [zIndex]([MGLayoutBox zIndex]), and [fixed positioning]([MGLayoutBox fixedPosition]), as well as some other unique extensions.

For child view layout, **MGBoxKit** defaults to a layout algorithm similar to CSS's `display:block`, with each child box positioned below its previous sibling. There is also a grid style layout algorithm, similar to CSS's `float:left`. And individual child boxes can also optionally exempt themselves from automatic layout, having their position instead defined by their frame origin (thus the same as standard `UIView` positioning). The child box layout strategy is set by the [contentLayoutMode]([MGLayoutBox contentLayoutMode]) property.

See the [Positioning and Layout Guide]() for discussion and examples of how to use the extended layout features.

## Interaction, Observing, and Events

**MGBoxKit** takes an extremely minimalist approach to handling user interaction and events. To handle tap events on a box, it's as simple as assigning a block to the [onTap]([MGLayoutBox onTap) property.

    box.onTap = ^{
        NSLog(@"i've been tapped!");
    };

The same goes for swiping, long pressing, keypath observing, control events, and custom events.

    // respond to a value change
    [box onChangeOf:@"selected" do:^{
       NSLog(@"my selected state changed to: %@", box.selected ? @"ON" : @"OFF");
    }];

    // respond to a control event
    [button onControlEvent:UIControlEventTouchUpInside do:^{
        NSLog(@"i've been tapped!");
    }];
  
    // define and respond to a custom event
    [earth on:@"ChangedShape" do:^{
        NSLog(@"the earth has changed shape");
    }];
    [earth trigger:@"ChangedShape"];
    
See the [Blocks Based Events Guide](Blocks%20Based%20Events%20Guide.html) for discussion and further examples.

## MGBoxKit vs UITableView

**MGBoxKit** allows rapid building of tables with much simpler code requirements than `UITableView`. Sections and rows can be added, removed, reordered, and animated with very minimal, easy to read code. No delegates or data sources required.

There is also built in support for lightweight markup (similar to Markdown), allowing you to create bold, italics, underlined, monospaced, and coloured portions of text in table rows with minimal effort. Additionally, table rows can be multiline, automatically adjusting their height to suit the given text.

Table rows accept arbitrary arrays of `UIView`, `NSString`, and `UIImage` objects for their left, middle, and right contents. Font, colour, and line height properties are provided for text styling. Content item spacing, positioning, and alignment can be adjusted with a selection of per row properties.

There is a downside. As of yet, **MGBoxKit** tables do not provide cell reuse functionality like in `UITableView`, so there are performance and memory limits to table sizes. Although a reuse/caching system is in development, if you need to build a table with hundreds or thousands of rows right now, `UITableView` is still the better option.

See the [Tables and Grids Guide](Tables%20and%20Grids%20Guide.html) for discussion and examples of how to use **MGBoxKit** for table building.

## MGBoxKit vs UICollectionView

Every **MGBoxKit** box has a child box layout strategy property which can be switched between table and grid. The grid layout strategy is similar to CSS's `float:left`, but without the float clear hassles.

While `UICollectionView` provides an advanced, flexible layout engine, capable of a wide and configurable variety of layout strategies, it comes at the price of greater code complexity. An **MGBoxKit** grid layout can be achieved in one line of code.

Individual boxes in the grid have adjustable margins for each edge, and the container box has adjustable padding. All box adding, removing, and reordering can be animated, with very simple code.

See the [Tables and Grids Guide](Tables%20and%20Grids%20Guide.html) for discussion and examples of how to use **MGBoxKit** for grid building.

## Terminology

### Boxes

The MGLayoutBox protocol is the core interface of **MGBoxKit**, defining the layout and interaction features common to MGBox, MGLine, MGScrollView, and their derivatives. The base class, MGBox, is a thin wrapper around `UIView`, and can be used in place of `UIView` in almost any situation.

To distinguish between plain `UIView` instances and views that implement MGLayoutBox, the latter are referred to as **boxes**, while all views that are not part of **MGBoxKit** are referred to simply as **views**. When you see the word **box**, you can think of it as shorthand for "a view that implements the MGLayoutBox protocol", or simply "an **MGBoxKit** view".

### Lines

When discussing table rows in `UITableView`, the table row class is `UITableViewCell`, thus rows are referred to as **cells**. In **MGBoxKit**, the table row class is MGLine, thus rows are referred to as **lines**. Although often the term **row** will be used when talking about tables, and as such should be considered synonymous with **line** and MGLine. 

### Containers

When the documentation talks about **containers** it is referring to a **box** (thus an MGLayoutBox) that has child **boxes**. This could mean MGBox, an MGScrollView, or some derivative. This is to distinguish `superviews` that can lay out their children using MGLayoutBox features (margins, padding, zIndex, tables, grids, etc), as separate from `superviews` that are not part of **MGBoxKit** and thus cannot lay out their children using MGLayoutBox features.

### Table Sections

To provide quick access to building tables with a similar visual style to `UITableView`'s grouped mode in iOS 6, pre-styled table section and row class are provided. But they have not yet been updated to provide a styling suitable for iOS 7 apps, so at this stage should be used as example code only.

MGTableBoxStyled is a thin wrapper of MGTableBox, which in turn is a thin wrapper of MGBox. MGBox provides no default styling (being as close to a raw `UIView` as it gets), while MGTableBox again provides no default styling, but has a more table-like interface for adding/removing rows. MGTableBoxStyled takes it one step further, acting visually as a table section, with rounded corners and etched row separators in a quasi iOS 6 visual style.

Additionally, MGLineStyled is a thin wrapper of MGLine, providing some minimum default content styling.

See the [Tables and Grids Guide](Tables%20and%20Grids%20Guide.html) for discussion and examples of how to make custom table section styles.

## Subclassing Tips

While `MGLine` and `MGScrollView` rarely need subclassing, it's often useful to subclass `MGBox` when building things like items in a grid container, or for any generic views that you might want to layout using `MGLayoutBox` layout rules (eg margins, zIndex, etc).

All `MGBox` and `MGLine` instances call `setup` from `initWithFrame:` and `initWithCoder:`, thus making it a good location to apply any custom styling such as margins, padding, text and background colours, fonts, etc. You should probably call `[super setup]` in here.

Additionally you might want to override the standard `layout` method, if you want to perform tasks before or after layout. You should almost certainly call `[super layout]` in your custom layout method.