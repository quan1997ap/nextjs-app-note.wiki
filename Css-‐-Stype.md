1. Global CSS
 + file css name:  **app.css**
  ```
     @import '@/styles/app.css'
     <div className='red'>
  ```
2. CSS Modules
  + Tự sinh id cho class để tránh trùng lặp => Không bị ghi đè class
  + file css name ( thêm .module ):  **app.module.css**
  ```
     @import x form '@/styles/appx.modules.css'
     @import y form '@/styles/appy.modules.css'

     <div className={ x['red'] }>

     <div className={ y['red'] }>
  ```
3. Sass