-Truy cập route register - thành công
Method: POST
URL: http://localhost:3000/auth/register
Kết quả: "message": "User registered successfully!"
![alt text](<public/images/Screenshot 2025-09-27 165700.png>)
![alt text](<public/images/Screenshot 2025-09-27 165854.png>)

-Truy cập route login - thành công
Method: POST
URL: http://localhost:3000/auth/login
Kết quả: "message": "Logged in successfully",
    "user": {
        "_id": "68d7b4e3075dfc63975c2aa0",
        "username": "My",
        "password": "$2b$10$XY4l0AB/9EDRL.l3ctvIL.j.b0qchU8C/5oCbF3rCNOVmfKX0hIHy",
        "__v": 0
    }
![alt text](<public/images/Screenshot 2025-09-27 170149.png>)

-Truy cập route login -không thành công sai mật khẩu
Method: POST
URL: http://localhost:3000/auth/login
Kết quả: Unauthorized
![alt text](<public/images/Screenshot 2025-09-27 170650.png>)

-Truy cập route login -không thành công sai tên đăng nhập
Method: POST
URL: http://localhost:3000/auth/login
Kết quả: Unauthorized
![alt text](<public/images/Screenshot 2025-09-27 170631.png>)

-Truy cập route profile -thành công khi đã đăng nhập
Method: GET
URL: http://localhost:3000/auth/profile
Kết quả:"message": "Profile data",
    "user": {
        "_id": "68d7b4e3075dfc63975c2aa0",
        "username": "My",
        "password": "$2b$10$XY4l0AB/9EDRL.l3ctvIL.j.b0qchU8C/5oCbF3rCNOVmfKX0hIHy",
        "__v": 0
    }
![alt text](<public/images/Screenshot 2025-09-27 170448.png>)

-Truy cập route logout -thành công 
Method: GET
URL: http://localhost:3000/auth/logout
Kết quả: "message": "Logged out"
![alt text](<public/images/Screenshot 2025-09-27 170958.png>)

-Truy cập route profile - thất bại - sau khi đăng xuất
Method: GET
URL: http://localhost:3000/auth/profile
Kết quả: "message": "Not authenticated"
![alt text](<public/images/Screenshot 2025-09-27 171149.png>)