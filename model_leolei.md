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