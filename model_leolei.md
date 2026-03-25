### 3.课程表（Course）
| 字段名 | 数据类型 | 约束 | 说明 |
|--------|----------|------|------|
| course_id | INT | PRIMARY KEY, AUTO_INCREMENT | 课程ID（主键） |
| course_code | VARCHAR(20) | NOT NULL, UNIQUE | 课程编号 |
| course_name | VARCHAR(100) | NOT NULL | 课程名称 |
| credit | DECIMAL(3,1) | NOT NULL | 学分 |
| teacher_id | INT | FOREIGN KEY | 授课教师ID（关联教师表） |
| semester | VARCHAR(20) | NOT NULL | 开课学期 |
| max_students | INT | DEFAULT 100 | 最大选课人数 |
| status | ENUM('active', 'closed') | DEFAULT 'active' | 课程状态 |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |

### 4.选课成绩表（enrollments）
| 字段名 | 数据类型 | 约束 | 说明 |
|--------|----------|------|------|
| enrollment_id | INT | PRIMARY KEY, AUTO_INCREMENT | 选课记录ID |
| student_id | INT | NOT NULL, FOREIGN KEY | 学生ID（关联学生表） |
| course_id | INT | NOT NULL, FOREIGN KEY | 课程ID（关联课程表） |
| enroll_date | DATE | NOT NULL | 选课日期 |
| score | DECIMAL(5,2) | CHECK (score >= 0 AND score <= 100) | 成绩 |
| grade | CHAR(2) | - | 等级（A,B,C,D,F） |
| status | ENUM('enrolled', 'dropped', 'completed') | DEFAULT 'enrolled' | 选课状态 |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP | 更新时间 |