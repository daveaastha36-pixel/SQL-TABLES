FLIPCART SHOP 


CREATE TABLE flip_product (
    pid INT PRIMARY KEY,
    productname VARCHAR(255),
    productcategory VARCHAR(100),
    subcategory VARCHAR(100)
);
CREATE TABLE flip_category (
    catid INT PRIMARY KEY,
    categoryname VARCHAR(100) NOT NULL
);
CREATE TABLE flip_subcategory (
    subcategoryid INT PRIMARY KEY,
    subcategoryname VARCHAR(100) NOT NULL
);
CREATE TABLE flip_customer (
    customerid INT PRIMARY KEY,
    customername VARCHAR(100) NOT NULL,
    productid INT,
    categoryid INT,
    subcategoryid INT,
    FOREIGN KEY (productid) REFERENCES flip_product(pid),
    FOREIGN KEY (categoryid) REFERENCES flip_category(catid),
    FOREIGN KEY (subcategoryid) REFERENCES flip_subcategory(subcategoryid)
);
CREATE TABLE flip_employee (
    employeeid INT PRIMARY KEY,
    employeename VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2) NOT NULL,
    product VARCHAR(100),
    department VARCHAR(100)
);


 PHARMA COMPANY 


 CREATE TABLE pharma_medicine (
    medid INT PRIMARY KEY,
    medname VARCHAR(150) NOT NULL,
    medcategory VARCHAR(100) NOT NULL,
    medsubcategory VARCHAR(100) NOT NULL
);
CREATE TABLE pharma_category (
    catid INT PRIMARY KEY,
    catname VARCHAR(100) NOT NULL
);
CREATE TABLE pharma_subcategory (
    subid INT PRIMARY KEY,
    subname VARCHAR(100) NOT NULL
);
CREATE TABLE pharma_medprice (
    medicineid INT PRIMARY KEY,
    medicinename VARCHAR(150) NOT NULL,
    medicineprice DECIMAL(10,2) NOT NULL,
    med_mfdate DATE NOT NULL,
    med_exdate DATE NOT NULL
);
CREATE TABLE pharma_customer (
    pid INT PRIMARY KEY,
    productname VARCHAR(150) NOT NULL,
    productquantity INT NOT NULL,
    price DECIMAL(10,2) NOT NULL
);
CREATE TABLE pharma_employee (
    empid INT PRIMARY KEY,
    empname VARCHAR(100) NOT NULL,
    pharma_department VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2) NOT NULL
);


STUDENTMANAGMENT



CREATE TABLE student (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100) NOT NULL,
    gender VARCHAR(10),
    dob DATE,
    phone VARCHAR(15),
    email VARCHAR(100)
);
CREATE TABLE course (
    course_id INT PRIMARY KEY,
    course_name VARCHAR(100) NOT NULL,
    duration VARCHAR(50)
);CREATE TABLE enrollment (
    enrollment_id INT PRIMARY KEY,
    student_id INT,
    course_id INT,
    enrollment_date DATE,
    FOREIGN KEY (student_id) REFERENCES student(student_id),
    FOREIGN KEY (course_id) REFERENCES course(course_id)
);
CREATE TABLE marks (
    mark_id INT PRIMARY KEY,
    student_id INT,
    course_id INT,
    marks_obtained INT,
    total_marks INT,
    FOREIGN KEY (student_id) REFERENCES student(student_id),
    FOREIGN KEY (course_id) REFERENCES course(course_id)
);



TEACHER'S MANAGMENT



CREATE TABLE teacher (
    teacher_id INT PRIMARY KEY,
    teacher_name VARCHAR(100) NOT NULL,
    gender VARCHAR(10),
    phone VARCHAR(15),
    email VARCHAR(100),
    hire_date DATE
);
CREATE TABLE department (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL
);
CREATE TABLE subject (
    subject_id INT PRIMARY KEY,
    subject_name VARCHAR(100) NOT NULL
);
CREATE TABLE teacher_salary (
    salary_id INT PRIMARY KEY,
    teacher_id INT,
    salary DECIMAL(10,2) NOT NULL,
    month VARCHAR(20),
    FOREIGN KEY (teacher_id) REFERENCES teacher(teacher_id)
);
