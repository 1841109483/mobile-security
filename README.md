# mobile-security
移动安全系统、移动安全检测系统、移动app检测、移动安全app合规检测


# 移动安全检测系统
# 移动安全检测系统简述

移动安全检测系统是基于Django+Vue开发的现代化APK安全分析平台，专门用于Android应用的安全检测和合规性评估。系统采用前后端分离架构，后端使用Django框架提供RESTful API服务，前端采用Vue构建响应式用户界面。
系统核心功能包括APK文件上传、深度安全分析、合规性检查和报告生成。通过进行静态代码分析，能够检测权限滥用、组件安全漏洞、敏感API调用等安全问题。严格按照YD/T 3228-2023标准进行合规性检查，确保应用符合行业安全规范。
技术架构方面，后端使用MySQL数据库存储用户数据、任务信息和检测结果，支持JWT认证和权限管理。前端采用Vite构建工具，集成ECharts图表库提供数据可视化，支持实时任务状态监控和结果展示。系统提供完整的用户管理、报告生成等功能模块，支持PDF格式的安全检测报告导出。
[信息安全][网络安全][APP安全]



演示视频：【移动安全检测系统-目前只支持apk检测-网络安全-信息安全-毕业设计选题参考】https://www.bilibili.com/video/BV1kCHwz7Edc?vd_source=97984b4127eb90a391d8becfdefc0e9e

#毕业设计-
#毕设-
#网安毕设-
#网络安全毕设-
#计算机毕设-
#信息安全毕设-
#信安毕设-
#网络安全毕业设计-




**基于Django + Vue.js的现代化移动安全检测平台**

## 📋 项目概述

移动安全检测系统是一个专业的APK安全分析平台，支持APK文件上传、安全检测、合规性评估和报告生成等功能。系统采用前后端分离架构，提供现代化的Web界面和强大的后端分析能力。

### 🎯 主要功能

- **APK安全检测** - 基于androguard的深度安全分析
- **合规性检查** - 符合YD/T 3228-2023标准
- **风险等级评估** - 风险分类体系
- **报告生成** - 详细的PDF安全报告
- **用户管理** - 完整的权限控制系统
- **实时监控** - 任务状态实时跟踪

## 🚀 快速开始

### 环境要求

- **Python**: 3.8
- **Node.js**: 16
- **MySQL**: 8
### 一键启动 (推荐)

```bash
# Windows用户
start_simple.bat

# 访问地址
# 前端: http://localhost:3000
# 后端: http://localhost:8000
# 管理后台: http://localhost:8000/admin
# 默认账号: admin / admin123
```

### 手动启动

#### 1. 后端启动

```bash
# 安装依赖
pip install -r requirements.txt

# 数据库迁移
python manage.py migrate

# 创建超级用户
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.filter(username='admin').exists() or User.objects.create_superuser('admin', 'admin@example.com', 'admin123')"

# 启动服务器
python manage.py runserver
```

#### 2. 前端启动

```bash
cd frontend
npm install
npm run dev
```

## 🏗️ 技术架构

### 后端技术栈

- **框架**: Django 
- **API**: Django
- **数据库**: MySQ
- **认证**: JWT + Token
- **管理界面**: SimpleUI

### 前端技术栈

- **框架**: Vue
- **构建工具**: Vite
- **UI组件**: Element Plus
- **路由**: Vue Router 
- **图表**: ECharts



## 🔧 功能特性

### 1. 用户认证系统
- **用户注册/登录** - 安全的身份验证
- **权限管理** - 基于角色的访问控制
- **会话管理** - JWT Token认证
- **密码安全** - 加密存储和验证

### 2. APK安全检测
- **文件上传** - 支持拖拽上传，格式校验
- **深度分析** - 基于androguard的静态分析
- **权限检测** - 危险权限识别和评估
- **组件安全** - Activity、Service等组件安全检查
- **代码安全** - 敏感API调用和硬编码检测

### 3. 合规性检查
- **标准符合** - 符合YD/T 3228-2023标准
- **信息泄露** - 个人信息泄露行为检测
- **业务功能** - 业务功能调用机制分析
- **数据保护** - 用户数据保护措施检查

### 4. 风险等级评估
- **三级分类** - 高、中、低风险等级
- **智能评分** - 基于规则的风险评分算法
- **趋势分析** - 风险趋势和分布统计
- **建议措施** - 针对性的安全建议

### 5. 报告生成
- **PDF报告** - 专业的PDF格式安全报告
- **详细分析** - 包含所有检测结果和建议
- **批量下载** - 支持批量报告下载
- **历史记录** - 完整的扫描历史记录

### 6. 系统管理
- **任务监控** - 实时任务状态监控
- **用户管理** - 完整的用户管理系统
- **系统配置** - 灵活的系统参数配置
- **日志记录** - 详细的操作日志记录




## 🔍 安全检测内容

### 权限分析
- **危险权限检测** - 识别高风险权限使用
- **权限合理性** - 评估权限申请的必要性
- **权限滥用** - 检测权限的异常使用模式

### 组件安全
- **Activity安全** - 导出Activity的安全检查
- **Service配置** - Service组件的安全配置
- **BroadcastReceiver** - 广播接收器的安全设置
- **ContentProvider** - 内容提供者的访问控制

### 代码安全
- **敏感API** - 检测敏感API的调用
- **硬编码密钥** - 识别硬编码的密钥和密码
- **网络传输** - 网络通信的安全性检查
- **数据存储** - 本地数据存储的安全措施

### 合规性检查
- **个人信息保护** - 个人信息收集和使用合规性
- **数据安全** - 数据传输和存储安全
- **隐私政策** - 隐私政策合规性检查
- **用户同意** - 用户授权和同意机制

## 📊 数据模型

### 核心模型

#### ScanTask (扫描任务)
- **基本信息**: 任务ID、名称、状态、时间
- **文件信息**: APK文件路径、文件ID
- **用户关联**: 创建用户、权限控制
- **状态管理**: 待处理、处理中、已完成、失败

#### ScanReport (扫描报告)
- **报告信息**: 报告ID、任务关联、生成时间
- **分析结果**: 风险统计、问题列表、建议措施
- **文件存储**: PDF报告文件路径
- **状态跟踪**: 生成状态、下载次数

#### SecurityIssue (安全问题)
- **问题详情**: 问题类型、严重程度、描述
- **位置信息**: 文件路径、代码行号
- **修复建议**: 解决方案、最佳实践
- **关联关系**: 任务关联、报告关联

#### ComplianceCheck (合规检查)
- **检查项目**: 检查类型、检查内容
- **结果状态**: 通过、不通过、警告
- **标准符合**: 相关标准、合规要求
- **改进建议**: 合规性改进措施

## 🚀 部署指南

### 开发环境部署

1. **克隆项目**
```bash
git clone <repository-url>
cd mobile_security/myproject
```

2. **安装依赖**
```bash
# 后端依赖
pip install -r requirements.txt

# 前端依赖
cd frontend
npm install
```

3. **数据库配置**
```bash
# 创建数据库
mysql -u root -p
CREATE DATABASE mobile_security CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

# 数据库迁移
python manage.py migrate
```

4. **启动服务**
```bash
# 后端
python manage.py runserver

# 前端
cd frontend
npm run dev
```




## 🔧 配置说明

### 数据库配置

```python
# settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'mobile_security',
        'USER': 'your_username',
        'PASSWORD': 'your_password',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
```

### Redis配置 (可选)

```python
# settings.py
CELERY_BROKER_URL = 'redis://localhost:6379/0'
CELERY_RESULT_BACKEND = 'redis://localhost:6379/0'
```

### 文件存储配置

```python
# settings.py
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

## 🛠️ 开发指南

### 自定义报告模板

1. **创建报告模板**
```html
<!-- templates/reports/custom_report.html -->
<!DOCTYPE html>
<html>
<head>
    <title>安全检测报告</title>
</head>
<body>
    <!-- 报告内容 -->
</body>
</html>
```

2. **修改报告生成逻辑**
```python
def generate_report(self, template_name='reports/custom_report.html'):
    """生成自定义报告"""
    # 实现报告生成逻辑
    pass
```









## 📞 联系我们

- **Wechat**: MrN1579
- **邮箱支持**: 1841109483@qq.com


## 🙏 致谢

感谢以下开源项目的支持：

- 我自己












# mobile-security
Mobile security system, mobile security detection system, mobile app detection, mobile security app compliance detection


#Mobile security detection system
#Overview of Mobile Security Detection System

The mobile security detection system is a modern APK security analysis platform developed based on Django Vue, specifically designed for security detection and compliance assessment of Android applications. The system adopts a front-end and back-end separation architecture, with the back-end using the Django framework to provide RESTful API services, and the front-end using Vue to build a responsive user interface.
The core functions of the system include APK file upload, deep security analysis, compliance checks, and report generation. By conducting static code analysis, it is possible to detect security issues such as permission abuse, component security vulnerabilities, and sensitive API calls. Strictly follow the YD/T 3228-2023 standard for compliance checks to ensure that the application complies with industry safety regulations.
In terms of technical architecture, the backend uses MySQL database to store user data, task information, and detection results, and supports JWT authentication and permission management. The front-end adopts Vite construction tool, integrates ECharts chart library to provide data visualization, supports real-time task status monitoring and result display. The system provides complete user management, report generation and other functional modules, and supports exporting security detection reports in PDF format.
[Information Security] [Network Security] [APP Security]


**A modern mobile security detection platform based on Django+Vue.js**

##  📋  Project Overview

The mobile security detection system is a professional APK security analysis platform that supports functions such as APK file upload, security detection, compliance assessment, and report generation. The system adopts a front-end and back-end separation architecture, providing a modern web interface and powerful back-end analysis capabilities.

###  🎯  Main functions

-APK Security Detection - Deep Security Analysis Based on Androguard
-Compliance Inspection - Compliant with YD/T 3228-2023 Standard
-Risk Level Assessment - Risk Classification System
-Report Generation - Detailed PDF Security Report
-* * User Management * * - Complete Permission Control System
-Real time monitoring - Real time tracking of task status

##  🚀  Quick Start

###Environmental requirements

- **Python**: 3.8
- **Node.js**: 16
- **MySQL**: 8
###One click start (recommended)

```bash
#Windows users
start_simple.bat

#Access address
#Front end: http://localhost:3000
#Backend: http://localhost:8000
#Management backend: http://localhost:8000/admin
#Default account: admin/admin123
```

###Manually start

#### 1. Backend startup

```bash
#Install dependencies
pip install -r requirements.txt

#Database migration
python manage.py migrate

#Create Super User
python manage.py shell -c "from django.contrib.auth.models import User; User.objects.filter(username='admin').exists() or User.objects.create_superuser('admin', ' admin@example.com ', 'admin123')"

#Start the server
python manage.py runserver
```

#### 2. Front end startup

```bash
cd frontend
npm install
npm run dev
```

##  🏗️  Technical Architecture

###Backend technology stack

-* * Framework * *: Django
- **API**: Django
-* * Database * *: MySQ
-* * Authentication * *: JWT+Token
-* * Management Interface * *: SimpleUI

###Front end technology stack

-Framework: Vue
-* * Building Tool * *: Vite
-UI Component: Element Plus
-* * Routing * *: Vue Router
-* * Chart * *: ECharts



##  🔧  Features

### 1. User authentication system
-* * User Registration/Login * * - Secure Authentication
-* * Permission Management * * - Role based Access Control
-* * Session Management * * - JWT Token Authentication
-* * Password Security * * - Encrypt Storage and Verification

### 2. APK Security Check
-* * File Upload * * - Supports drag and drop upload, format verification
-Deep Analysis - Static Analysis Based on Androguard
-* * Permission Detection * * - Identification and Evaluation of Dangerous Permissions
-* * Component Security * * - Activity, Service, and other component security checks
-Code Security - Sensitive API Call and Hard Code Detection

### 3. Compliance check
-* * Compliant with * * - Compliant with YD/T 3228-2023 standard
-* * Information Leakage * * - Personal Information Leakage Behavior Detection
-* * Business Function * * - Analysis of Business Function Call Mechanism
-* * Data Protection * * - Inspection of User Data Protection Measures

### 4. Risk level assessment
-* * Level 3 Classification * * - High, Medium, and Low Risk Levels
-Intelligent Scoring - Rule based Risk Scoring Algorithm
-Trend Analysis - Risk Trends and Distribution Statistics
-* * Suggested measures * * - Targeted security recommendations

### 5. Report Generation
-* * PDF Report * * - Professional PDF format security report
-* * Detailed Analysis * * - Includes all test results and recommendations
-* * Batch Download * * - Supports batch report download
-* * History * * - Complete scan history

### 6. System Administration
-* * Task Monitoring * * - Real time Task Status Monitoring
-* * User Management * * - Complete User Management System
-* * System Configuration * * - Flexible System Parameter Configuration
-* * Log Record * * - Detailed Operation Log Record




##  🔍  Safety testing content

###Permission analysis
-* * Dangerous Permission Detection * * - Identify high-risk permission usage
-Reasonableness of Permissions - Necessity of Evaluating Permission Applications
-* * Abuse of Permissions * * - Detect abnormal usage patterns of permissions

###Component Security
-Activity Security - Export Activity Security Check
-Service Configuration - Security Configuration of Service Components
-BroadcastReceiver - Security Settings for Broadcast Receiver
-ContentProvider - Access Control for Content Providers

###Code Security
-Sensitive API - Detect calls to sensitive APIs
-* * Hard coded Key * * - Identify hard coded keys and passwords
-Network Transmission - Security Check of Network Communication
-* * Data Storage * * - Security Measures for Local Data Storage

###Compliance check
-* * Personal Information Protection * * - Compliance with Personal Information Collection and Use
-* * Data Security * * - Data Transmission and Storage Security
-Privacy Policy Compliance Check
-* * User Consent * * - User Authorization and Consent Mechanism

##  📊  data model

###Core Model

####ScanTask
-Basic Information: Task ID, Name, Status, Time
-* * File Information * *: APK file path, file ID
-* * User Association * *: Creating Users and Controlling Permissions
-* * Status Management * *: Pending, Processing, Completed, Failed

####ScanReport
-* * Report Information * *: Report ID, task association, generation time
-Analysis Results: Risk Statistics, Problem List, Suggested Measures
-* * File Storage * *: PDF Report File Path
-* * Status tracking * *: Generate status, download count

####Security Issue
-* * Problem Details * *: Problem Type, Severity, Description
-* * Location information * *: file path, code line number
-* * Repair Suggestions * *: Solutions, Best Practices
-* * Association Relationship * *: Task Association, Report Association

####Compliance Check
-* * Inspection Items * *: Inspection Type, Inspection Content
-* * Result Status * *: Passed, Failed, Warning
-* * Standards comply with * *: relevant standards and compliance requirements
-Improvement suggestion: Compliance improvement measures

##  🚀  Deployment Guide

###Development environment deployment

1. * * Cloning project**
```bash
git clone <repository-url>
cd mobile_security/myproject
```

2. * * Install dependencies**
```bash
#Backend dependencies
pip install -r requirements.txt

#Front end dependencies
cd frontend
npm install
```

3. * * Database Configuration**
```bash
#Create database
mysql -u root -p
CREATE DATABASE mobile_security CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

#Database migration
python manage.py migrate
```

4. * * Start the service**
```bash
#Backend
python manage.py runserver

#Front end
cd frontend
npm run dev
```




##  🔧  Configuration Instructions

###Database configuration

```python
# settings.py
DATABASES = {
'default': {
'ENGINE': 'django.db.backends.mysql',
'NAME': 'mobile_security',
'USER': 'your_username',
'PASSWORD': 'your_password',
'HOST': 'localhost',
'PORT': '3306',
}
}
```

###Redis configuration (optional)

```python
# settings.py
CELERY_BROKER_URL = ' redis://localhost:6379/0 '
CELERY_RESULT_BACKEND = ' redis://localhost:6379/0 '
```

###File storage configuration

```python
# settings.py
MEDIA_URL = '/media/'
MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
```

##  🛠️  Development Guide

###Customize report template

1. * * Create a report template**
```html
<!-- templates/reports/custom_report.html -->
<!DOCTYPE html>
<html>
<head>
<title>Security Inspection Report</title>
</head>
<body>
<! -- Report Content -->
</body>
</html>
```

2. * * Modify the report generation logic**
```python
def generate_report(self, template_name='reports/custom_report.html'):
Generate custom report
#Implement report generation logic
pass
```









##  📞  Contact Us

- **Wechat**: MrN1579
-Email support: 1841109483@qq.com


##  🙏  Acknowledgments

Thank you for the support of the following open-source projects:

-I myself








