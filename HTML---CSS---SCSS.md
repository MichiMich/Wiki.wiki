# Place two divs beside each other
See: [divs beside each other](https://coder-coder.com/display-divs-side-by-side/#flexbox-method)

![grafik](https://user-images.githubusercontent.com/31065571/183239929-05dfc254-a1a1-4e5e-b195-a47ec0bf8527.png)

Since this had me multiple times, here is one pretty simple method:

**html**:
```
<div class="flex-container">

  <div class="flex-child magenta">
    Flex Column 1
  </div>
  
  <div class="flex-child green">
    Flex Column 2
  </div>
  
</div>
```
**CSS**:
```
.flex-container {
    display: flex;
}

.flex-child {
    flex: 1;
    border: 2px solid yellow;
}  

.flex-child:first-child {
    margin-right: 20px;
} 
```