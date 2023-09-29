# Center a div

* In HTML create a container and the div you want to center

```HTML
    <div class="container">
      <div class="box">center this div</div>
    </div>
``````

* In CSS use flexbox

```CSS
    .container {
        display: flex;
        align-items: center;
        justify-content: center;
    }
```