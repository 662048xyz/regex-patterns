# Regex Patterns 常用正则表达式集合

一个精心整理的常用正则表达式集合，覆盖开发中最常见的验证场景。

[![GitHub stars](https://img.shields.io/github/stars/toolarc/regex-patterns.svg?style=social)](https://github.com/toolarc/regex-patterns)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[English](./README.md)

## 🎯 在线测试

访问 [ToolArc 正则表达式测试器](https://662048.xyz/tools/regex-tester/) 在线测试这些正则表达式。

## 📚 正则表达式列表

### 📧 邮箱验证

```regex
^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$
```

**示例**:
- ✅ `user@example.com`
- ✅ `test.name+tag@domain.co.uk`
- ❌ `invalid@.com`

---

### 📱 手机号码 (中国大陆)

```regex
^1[3-9]\d{9}$
```

**示例**:
- ✅ `13812345678`
- ✅ `19912345678`
- ❌ `12345678901`

---

### 🌐 URL 地址

```regex
^https?:\/\/(www\.)?[-a-zA-Z0-9@:%._\+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b([-a-zA-Z0-9()@:%_\+.~#?&//=]*)$
```

**示例**:
- ✅ `https://example.com`
- ✅ `http://sub.domain.com/path?query=1`
- ❌ `ftp://invalid`

---

### 🌍 IPv4 地址

```regex
^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$
```

**示例**:
- ✅ `192.168.1.1`
- ✅ `255.255.255.0`
- ❌ `256.1.1.1`

---

### 🆔 身份证号 (中国)

```regex
^[1-9]\d{5}(18|19|20)\d{2}(0[1-9]|1[0-2])(0[1-9]|[12]\d|3[01])\d{3}[\dXx]$
```

**说明**: 匹配 18 位中国身份证号

---

### 🔢 数字验证

**整数**:
```regex
^-?\d+$
```

**正整数**:
```regex
^[1-9]\d*$
```

**浮点数**:
```regex
^-?\d+(\.\d+)?$
```

**保留两位小数**:
```regex
^-?\d+(\.\d{1,2})?$
```

---

### 📅 日期格式

**YYYY-MM-DD**:
```regex
^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$
```

---

### 🔐 密码强度

**弱密码** (6-20 位):
```regex
^.{6,20}$
```

**中等密码** (包含字母和数字):
```regex
^(?=.*[a-zA-Z])(?=.*\d).{8,20}$
```

**强密码** (包含大小写、数字、特殊字符):
```regex
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,20}$
```

---

### 📝 用户名验证

```regex
^[a-zA-Z][a-zA-Z0-9_]{2,15}$
```

**说明**: 字母开头，3-16 位，允许字母数字下划线

---

## 🛠️ JavaScript 使用示例

```javascript
// 验证邮箱
const emailRegex = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
console.log(emailRegex.test('user@example.com')); // true

// 验证手机号
const phoneRegex = /^1[3-9]\d{9}$/;
console.log(phoneRegex.test('13812345678')); // true

// 提取所有 URL
const text = 'Visit https://662048.xyz and https://github.com';
const urls = text.match(/https?:\/\/[^\s]+/g);
console.log(urls); // ['https://662048.xyz', 'https://github.com']
```

## 🤝 贡献

欢迎提交更多常用正则表达式！请通过 Issue 或 Pull Request 添加。

## 📄 许可证

[MIT License](./LICENSE)

---

Made with ❤️ by [ToolArc](https://662048.xyz)
