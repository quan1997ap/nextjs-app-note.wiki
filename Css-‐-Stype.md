1. Global CSS
 + file css name:  **app.css**
  ```
     @import '@/styles/app.css'
     <div className='red'>
  ```
2. CSS Modules
  + Tự sinh id cho class để tránh trùng lặp 
  + file css name ( thêm .module ):  **app.module.css**
  ```
      @import class form '@/styles/app.modules.css'
     <div className={ x['red'] }>
  ```
3. Sass