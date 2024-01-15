## 1. Global CSS
 + file css name:  **app.css**
  ```
     @import '@/styles/app.css'
     <div className='red'>
  ```
## 2. CSS Modules
  + Tự sinh id cho class để tránh trùng lặp => Không bị ghi đè class
  + file css name ( thêm .module ):  **app.module.css**
  ```
     @import x form '@/styles/appx.modules.css'
     @import y form '@/styles/appy.modules.css'

     <div className={ x['red'] }>

     <div className={ y['red'] }>
  ```
![image](https://github.com/quan1997ap/nextjs-app-note/assets/38683698/58329faf-cbdb-401e-99c5-fb42f8b27835)

## 3. Sass