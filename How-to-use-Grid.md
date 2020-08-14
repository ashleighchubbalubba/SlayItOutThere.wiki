# How to use `Grid` in pg-gatsby

## `Grid` Folder
```.
├── Grid
│   ├── __tests__
│        └── __snapshots__
|   └── GridCol.tsx
|   └── GridRow.tsx
|   └── index.tsx
└──
```

## How to import `Grid`
`import { GridRow, GridCol } from 'styleComponents/Grid';`

## What is `Grid`?
- [A grid is a structure comprising a series of lines (vertical or intersecting) that divide a page into columns or modules](https://www.smashingmagazine.com/2017/12/building-better-ui-designs-layout-grids/)
- `Grid` is comprised of `GridRow` and `GridCol` components, representing rows and columns of a grid
- In our [design system](https://www.figma.com/file/DCDKkOaO45Qh05pNIUFQZQ/Policygenius-Design-System?node-id=0%3A2493), our rows have a certain # of maximum column spans for each screen size:
  1. Desktop: 1 row = 12 Columns
  2. Tablet: 1 row = 12 Columns
  3. Mobile: 1 row = 4 Columns

## How to use `GridRow` and `GridCol`
- `GridRow` acts as the parent to wrap as many `GridCol` children
- `GridCol` takes in props {`desktop`, `tablet`, `mobile`} to indicate how many columns the `GridCol` should span, and for which screen sizes the column should render
  - `boolean | number` type
- Example: 
```
<GridRow>
  <GridCol desktop={5} tablet={5} mobile={1}>
  <GridCol desktop={7} tablet={7} mobile={3}>
</GridRow>
```
- The total count for `desktop`, `tablet`, `mobile` per `GridRow` should equal the # of maximum column spans for each screen size
  - In the example above, the desktop values are `5` and `7`, which sum to a correct total of 12 
  - In the example above, the tablet values are `5` and `7`, which sum to a correct total of 12 
  - In the example above, the mobile values are `1` and `3`, which sum to a correct total of 4

## How to conditionally render `GridRow`
- Sometimes in Figma designs, you may only need a `GridRow` to be shown for certain screen sizes
- Use the props {`desktop`, `mobile`, `tablet`} in `GridRow` to specify which screen sizes you want the row to render for
- Example: only rendering for desktop
```
<GridRow desktop tablet={false} mobile={false}>
  <GridCol desktop={5}>
</GridRow>
```

## How to conditionally render `GridCol`
- Sometimes in Figma designs, you may only need a `GridCol`(s) to be shown for certain screen sizes
- Example: 
```
<GridRow>
  <GridCol desktop={1}>
    <Text className={styles.question} type={3} font="a" color="primary-1">
      Q
    </Text>
  </GridCol>
  <GridCol desktop={8} tablet={12} mobile={4}>
    <Text className={styles.title} type={2} font="a" tag="h1">
      {title}
    </Text>
  </GridCol>
  <GridCol desktop={3} />
</GridRow>
```
- In the example above, the first and last `<GridCol>` are only displayed in desktop. The total amount of columns {1 + 8 + 3} equals 12, which is correct.
- For tablet and mobile, the first and last `<GridCol>` are not rendered. The total amount of columns for tablet {12} equals 12, and the total number of columns for mobile {4} equals 4, which are correct.
- NOTE: it is super important to make sure the numbers add up correctly.  This is not as noticeable on more advanced browsers, but it may mess things up in IE!

## How to add Rows within Rows
- Sometimes in Figma designs, you may need to embed `GridRows` within `GridRows`.
- Lets say you have a two column page, and in each of those columns, you have more rows/columns (For example, our [site-structure](https://www.figma.com/file/kSkTR4TusakhrwjnDAYgzy/Site-Structure?node-id=148%3A0) project where on the left-hand side, we have a nav bar, and on the right hand side we have the article content)
- To prevent another set of 12/12/4 columns to be created in that embedded GridRow with its respective margins, specify the new column amount through the existing `desktop`,`tablet`,`mobile` props that has a `boolean | number` type
```
<GridRow desktop tablet mobile> 
// show GridRow on desktop (default 12 columns), tablet (default 12 columns), and mobile (default 4 columns)
  <GridCol desktop={3} /> // show GridCol only on desktop, span of 3
  <GridCol desktop={9} tablet={12} mobile={4}>
  // show GridCol on desktop (span of 9), tablet (span of 12), and mobile (span of 4)
   <GridRow desktop={9} tablet={12} mobile={4}>
   // show GridRow on desktop (default 12 columns, change to 9 columns), tablet (default 12 columns), and mobile (default 4 columns)
   columns)
     <GridCol desktop={1} />
     <GridCol desktop={7} tablet={12} />
     <GridCol desktop={1} mobile={4}/>
   </GridRow>
  </GridCol>
</GridRow>
```

- In this example, the embedded Row count above:
  1. for desktop, 3 + (1 + 7 + 1) = 12
  2. for tablet, 12 = 12
  3. for mobile, 4 = 4