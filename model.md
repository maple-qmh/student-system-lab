### 1. 学生表 (Student)
| 字段名 | 数据类型 | 约束 | 描述 |
| :--- | :--- | :--- | :--- |
| student_id | VARCHAR(20) | PRIMARY KEY | 学号 |
| name | VARCHAR(50) | NOT NULL | 姓名 |
| gender | ENUM('男', '女') | DEFAULT '男' | 性别 |
| enroll_date | DATE | NOT NULL | 入学日期 |

### 2. 教师表 (Teacher)
| 字段名 | 数据类型 | 约束 | 描述 |
| :--- | :--- | :--- | :--- |
| teacher_id | VARCHAR(20) | PRIMARY KEY | 教师工号 |
| name | VARCHAR(50) | NOT NULL | 姓名 |
| department | VARCHAR(100) | - | 院系名称 |