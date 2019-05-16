### DashboardCard

#### Props

* title - Card title
* linkTitle - Title of the clickable link
* link - Onclick destination link
* icon - card's icon
* child components - Card's content

The following icons are available:

- list
- flipToFront
- turnedInNot

Usage:

```html
<DashboardCard icon={"list"} title={"bulder"} linkTitle={"Go to builder"} link={"/builder"}>
  <p>Card's content</p>
</DashboardCard>
```

### SubNavbar

#### Props

 * centered (true / false) - Specify if childrens should be displayed in the center
 * child components - SubNavbar actions
 
 Usage:
 
 ```html
<Layout>
    <SubNavbar centered={true}>
      <p>Test</p>
    </SubNavbar>
  <Dashboard/>
</Layout>
```

### Advertisement

#### Props
 Usage:
 
 ```html
<Layout>
    <Advertisement/>
</Layout>
```

### InfoCard

#### Props

* title - Card title
* child components - Card's content

Usage:

```html
<InfoCard title="Accueil">
    <p>Card content</p>
</InfoCard>
```