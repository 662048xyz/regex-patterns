# Regex Patterns Collection

A curated collection of commonly used regular expressions, covering the most frequent validation scenarios in development.

[![GitHub stars](https://img.shields.io/github/stars/toolarc/regex-patterns.svg?style=social)](https://github.com/toolarc/regex-patterns)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

[中文文档](./README_zh.md)

## 🎯 Online Testing

Visit [ToolArc Regex Tester](https://662048.xyz/tools/regex-tester/) to test these regular expressions online.

## 📚 Pattern List

### 📧 Email Validation

```regex
^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$
```

**Examples:**
- ✅ `user@example.com`
- ✅ `test.name+tag@domain.co.uk`
- ❌ `invalid@.com`

---

### 🌐 URL Validation

```regex
^https?:\/\/(www\.)?[-a-zA-Z0-9@:%._\+~#=]{1,256}\.[a-zA-Z0-9()]{1,6}\b([-a-zA-Z0-9()@:%_\+.~#?&//=]*)$
```

**Examples:**
- ✅ `https://example.com`
- ✅ `http://sub.domain.com/path?query=1`
- ❌ `ftp://invalid`

---

### 🌍 IPv4 Address

```regex
^((25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)\.){3}(25[0-5]|2[0-4][0-9]|[01]?[0-9][0-9]?)$
```

**Examples:**
- ✅ `192.168.1.1`
- ✅ `255.255.255.0`
- ❌ `256.1.1.1`

---

### 📱 Phone Number (US)

```regex
^(\+1)?[-.\s]?\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}$
```

**Examples:**
- ✅ `+1 (234) 567-8900`
- ✅ `234-567-8900`

---

### 📱 Phone Number (China)

```regex
^1[3-9]\d{9}$
```

**Examples:**
- ✅ `13812345678`
- ✅ `19912345678`

---

### 🔢 Numbers

**Integer:**
```regex
^-?\d+$
```

**Positive Integer:**
```regex
^[1-9]\d*$
```

**Decimal:**
```regex
^-?\d+(\.\d+)?$
```

**Two Decimal Places:**
```regex
^-?\d+(\.\d{1,2})?$
```

---

### 📅 Date Formats

**YYYY-MM-DD:**
```regex
^\d{4}-(0[1-9]|1[0-2])-(0[1-9]|[12]\d|3[01])$
```

**MM/DD/YYYY:**
```regex
^(0[1-9]|1[0-2])\/(0[1-9]|[12]\d|3[01])\/\d{4}$
```

---

### 🔐 Password Strength

**Weak (6-20 chars):**
```regex
^.{6,20}$
```

**Medium (letters + numbers):**
```regex
^(?=.*[a-zA-Z])(?=.*\d).{8,20}$
```

**Strong (upper + lower + number + special):**
```regex
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{8,20}$
```

---

### 📝 Username

```regex
^[a-zA-Z][a-zA-Z0-9_]{2,15}$
```

**Description:** Starts with letter, 3-16 chars, allows letters, numbers, underscore

---

### 🏷️ HTML Tags

**Match HTML tags:**
```regex
<[^>]+>
```

**Strip HTML tags:**
```regex
<[^>]*>
```

---

## 🛠️ JavaScript Usage

```javascript
// Validate email
const emailRegex = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;
console.log(emailRegex.test('user@example.com')); // true

// Extract all URLs
const text = 'Visit https://662048.xyz and https://github.com';
const urls = text.match(/https?:\/\/[^\s]+/g);
console.log(urls); // ['https://662048.xyz', 'https://github.com']
```

## 🤝 Contributing

Contributions are welcome! Feel free to submit more useful regex patterns via Issues or Pull Requests.

## 📄 License

[MIT License](./LICENSE)

---

Made with ❤️ by [ToolArc](https://662048.xyz)
