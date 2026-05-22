---
name: crypto-architecture-kit
description: Crypto Architecture Kit提供统一的加解密算法框架，屏蔽底层算法库差异，通过ArkTS和C/C++接口提供密钥生成与转换、对称/非对称加解密、签名验签、消息摘要与MAC计算、密钥协商、密钥派生和安全随机数生成能力。
---

## 功能说明

Crypto Architecture Kit（加解密算法框架服务）屏蔽了底层第三方密码学算法库的差异，为开发者提供统一的安全算法框架。该服务涵盖密钥生成与转换、对称/非对称加解密、签名验签、消息摘要计算、消息认证码计算、密钥协商、密钥派生、安全随机数生成等完整的密码学能力。开发者可通过ArkTS和C/C++两种接口进行开发，当前底层仅支持OpenSSL实现。

密钥生成与转换能力支持对称密钥（AES、SM4、3DES、DES、ChaCha20、HMAC）和非对称密钥对（RSA、ECC、DSA、DH、SM2、X25519、Ed25519）的随机生成、指定参数生成以及通过二进制数据、PEM格式字符串进行密钥转换。加解密能力支持多种对称算法（AES-GCM/CBC/ECB/CCM、SM4-GCM/CBC/ECB、3DES、DES-ECB、ChaCha20/Poly1305）和非对称算法（SM2、RSA-PKCS1/PKCS1_OAEP），以及大数据量的分段加解密和AES-WRAP密钥封装。

签名验签能力支持SM2、RSA（PKCS1和PSS模式）、ECDSA等算法的签名与验签操作，包括分段签名验签和签名恢复。消息摘要支持SHA-256、SHA3、MD5等算法，消息认证码支持HMAC和CMAC计算。密钥协商支持ECDH、DH、X25519算法，密钥派生支持PBKDF2、HKDF、SCRYPT、X963KDF算法。此外还提供安全随机数生成和基于硬件熵源的安全随机数生成能力。

该服务不支持多线程并发操作，提供的大部分常用算法中部分（如MD5）不适用于对安全要求较高的场景，请开发者根据实际需求选择合适的算法。加解密算法库框架仅提供密钥的密码学操作，不提供密钥管理功能，如需系统级密钥管理请使用Universal Keystore Kit。

## 使用场景

当你的应用需要对敏感数据进行加密存储或传输时使用加解密能力。典型场景包括用户密码加密存储、通信数据加密传输、文件加密保护等。根据数据量大小选择单次加解密或分段加解密，根据安全需求选择对称加解密（高效，适合大量数据）或非对称加解密（安全性高，适合密钥交换）。

当你的应用需要验证数据完整性或进行身份认证时使用签名验签和消息摘要能力。典型场景包括数字签名验证、数据防篡改检测、消息完整性校验等。当你的应用需要在通信双方之间安全地协商共享密钥时使用密钥协商能力，当需要从密码或共享秘密中派生出加密密钥时使用密钥派生能力。

## 典型场景

- 如何使用AES-GCM模式对数据进行对称加解密？
- 如何使用RSA非对称密钥进行数据加解密？
- 如何使用SM2国密算法进行签名验签？
- 如何使用SM4国密算法进行对称加解密？
- 如何计算SHA-256或MD5消息摘要？
- 如何使用HMAC或CMAC计算消息认证码？
- 如何通过ECDH或X25519进行密钥协商？
- 如何使用PBKDF2或HKDF进行密钥派生？
- 如何生成安全的随机数？
- 如何将PEM格式字符串转换为非对称密钥对？

## 使用指南

**重要提示：** 本Kit的references目录下包含大量详细参考文档（114个文件）。在查询时，请根据用户的具体问题，仅加载references中与问题相关的MD文件进行阅读，不要一次性加载所有文件，以免上下文过长影响回答质量。先通过标题和描述判断哪些文件与当前问题相关，再针对性地读取。

## 参考文档

### 简介与概述

- [Crypto Architecture Kit简介](references/Crypto%20Architecture%20Kit简介.md) - 加解密算法框架服务整体介绍，包括能力范围、约束限制和基本概念
- [加解密介绍](references/加解密介绍.md) - 对称密钥和非对称密钥加解密操作的整体说明
- [对称密钥加解密算法规格](references/对称密钥加解密算法规格.md) - 对称密钥加解密支持的算法和参数规格详细说明
- [非对称密钥加解密算法规格](references/非对称密钥加解密算法规格.md) - 非对称密钥加解密支持的算法和参数规格详细说明
- [分段加解密说明](references/分段加解密说明.md) - 大数据量分段加解密的使用说明和注意事项
- [跨平台数据兼容实践指导](references/跨平台数据兼容实践指导.md) - 跨平台数据兼容性的实践指导说明

### 密钥生成与转换

- [密钥生成与转换介绍](references/密钥生成与转换介绍.md) - 密钥生成和转换功能的整体介绍
- [对称密钥生成和转换规格](references/对称密钥生成和转换规格.md) - 对称密钥生成和转换的算法规格说明
- [非对称密钥生成和转换规格](references/非对称密钥生成和转换规格.md) - 非对称密钥生成和转换的算法规格说明
- [随机生成对称密钥(ArkTS)](references/随机生成对称密钥(ArkTS).md) - 使用ArkTS接口随机生成对称密钥
- [随机生成对称密钥(C/C++)](references/随机生成对称密钥(C_C++).md) - 使用C/C++接口随机生成对称密钥
- [随机生成非对称密钥对(ArkTS)](references/随机生成非对称密钥对(ArkTS).md) - 使用ArkTS接口随机生成非对称密钥对
- [随机生成非对称密钥对(C/C++)](references/随机生成非对称密钥对(C_C++).md) - 使用C/C++接口随机生成非对称密钥对
- [指定密钥参数生成非对称密钥对(ArkTS)](references/指定密钥参数生成非对称密钥对(ArkTS).md) - 使用密钥参数生成非对称密钥对（ArkTS接口）
- [指定密钥参数生成非对称密钥对(C/C++)](references/指定密钥参数生成非对称密钥对(C_C++).md) - 使用密钥参数生成非对称密钥对（C/C++接口）
- [指定二进制数据转换对称密钥(ArkTS)](references/指定二进制数据转换对称密钥(ArkTS).md) - 将二进制数据转换为对称密钥（ArkTS接口）
- [指定二进制数据转换对称密钥(C/C++)](references/指定二进制数据转换对称密钥(C_C++).md) - 将二进制数据转换为对称密钥（C/C++接口）
- [指定二进制数据转换非对称密钥对(ArkTS)](references/指定二进制数据转换非对称密钥对(ArkTS).md) - 将二进制数据转换为非对称密钥对（ArkTS接口）
- [指定二进制数据转换非对称密钥对(C/C++)](references/指定二进制数据转换非对称密钥对(C_C++).md) - 将二进制数据转换为非对称密钥对（C/C++接口）
- [指定PEM格式字符串数据转换非对称密钥对(ArkTS)](references/指定PEM格式字符串数据转换非对称密钥对(ArkTS).md) - 将PEM格式字符串转换为非对称密钥对（ArkTS接口）
- [指定PEM格式字符串数据转换非对称密钥对(C/C++)](references/指定PEM格式字符串数据转换非对称密钥对(C_C++).md) - 将PEM格式字符串转换为非对称密钥对（C/C++接口）
- [使用私钥对象获取公钥对象(ArkTS)](references/使用私钥对象获取公钥对象(ArkTS).md) - 从私钥对象中获取对应的公钥对象（ArkTS接口）
- [使用私钥对象获取公钥对象(C/C++)](references/使用私钥对象获取公钥对象(C_C++).md) - 从私钥对象中获取对应的公钥对象（C/C++接口）
- [使用RSA私钥进行编码解码(ArkTS)](references/使用RSA私钥进行编码解码(ArkTS).md) - RSA私钥编码与解码操作（ArkTS接口）
- [使用RSA私钥进行编码解码(C/C++)](references/使用RSA私钥进行编码解码(C_C++).md) - RSA私钥编码与解码操作（C/C++接口）
- [使用ECC压缩/非压缩点格式转换(ArkTS)](references/使用ECC压缩_非压缩点格式转换(ArkTS).md) - ECC椭圆曲线点格式压缩与非压缩转换（ArkTS接口）
- [使用ECC压缩/非压缩点格式转换(C/C++)](references/使用ECC压缩_非压缩点格式转换(C_C++).md) - ECC椭圆曲线点格式压缩与非压缩转换（C/C++接口）
- [使用ECC压缩/非压缩公钥格式转换(ArkTS)](references/使用ECC压缩_非压缩公钥格式转换(ArkTS).md) - ECC公钥压缩与非压缩格式转换（ArkTS接口）
- [使用ECC压缩/非压缩公钥格式转换(C/C++)](references/使用ECC压缩_非压缩公钥格式转换(C_C++).md) - ECC公钥压缩与非压缩格式转换（C/C++接口）

### 签名验签

- [签名验签介绍及算法规格](references/签名验签介绍及算法规格.md) - 签名验签算法介绍及支持的规格说明
- [使用SM2密钥对签名验签(ArkTS)](references/使用SM2密钥对签名验签(ArkTS).md) - SM2国密算法签名验签（ArkTS接口）
- [使用SM2密钥对签名验签(C/C++)](references/使用SM2密钥对签名验签%20(C_C++).md) - SM2国密算法签名验签（C/C++接口）
- [SM2签名数据格式转换(ArkTS)](references/SM2签名数据格式转换(ArkTS).md) - SM2签名数据格式转换（ArkTS接口）
- [SM2签名数据格式转换(C/C++)](references/SM2签名数据格式转换%20(C_C++).md) - SM2签名数据格式转换（C/C++接口）
- [使用RSA密钥对（PKCS1模式）签名验签(ArkTS)](references/使用RSA密钥对（PKCS1模式）签名验签(ArkTS).md) - RSA PKCS1模式签名验签（ArkTS接口）
- [使用RSA密钥对（PKCS1模式）签名验签(C/C++)](references/使用RSA密钥对签名验签%20(PKCS1模式)(C_C++).md) - RSA PKCS1模式签名验签（C/C++接口）
- [使用RSA密钥对（PKCS1模式）签名及签名恢复(ArkTS)](references/使用RSA密钥对（PKCS1模式）签名及签名恢复(ArkTS).md) - RSA PKCS1模式签名及签名恢复（ArkTS接口）
- [使用RSA密钥对（PKCS1模式）签名恢复(C/C++)](references/使用RSA密钥对（PKCS1模式）签名恢复(C_C++).md) - RSA PKCS1模式签名恢复（C/C++接口）
- [使用RSA密钥对签名验签（PSS模式）(ArkTS)](references/使用RSA密钥对签名验签（PSS模式）(ArkTS).md) - RSA PSS模式签名验签（ArkTS接口）
- [使用RSA密钥对签名验签（PSS模式）(C/C++)](references/使用RSA密钥对签名验签%20(PSS模式)(C_C++).md) - RSA PSS模式签名验签（C/C++接口）
- [使用RSA密钥对分段签名验签（PKCS1模式）(ArkTS)](references/使用RSA密钥对分段签名验签（PKCS1模式）(ArkTS).md) - RSA PKCS1模式分段签名验签（ArkTS接口）
- [使用RSA密钥对分段签名验签（PKCS1模式）(C/C++)](references/使用RSA密钥对分段签名验签%20(PKCS1模式)(C_C++).md) - RSA PKCS1模式分段签名验签（C/C++接口）
- [使用ECDSA密钥对签名验签(ArkTS)](references/使用ECDSA密钥对签名验签(ArkTS).md) - ECDSA椭圆曲线签名验签（ArkTS接口）
- [使用ECDSA密钥对签名验签(C/C++)](references/使用ECDSA密钥对签名验签%20(C_C++).md) - ECDSA椭圆曲线签名验签（C/C++接口）

### 消息摘要

- [消息摘要计算介绍及算法规格](references/消息摘要计算介绍及算法规格.md) - 消息摘要算法介绍及支持的规格说明
- [消息摘要计算SHA256(ArkTS)](references/消息摘要计算SHA256(ArkTS).md) - SHA-256摘要计算（ArkTS接口）
- [消息摘要计算SHA256(C/C++)](references/消息摘要计算SHA256(C_C++).md) - SHA-256摘要计算（C/C++接口）
- [消息摘要计算SHA3(ArkTS)](references/消息摘要计算SHA3(ArkTS).md) - SHA3摘要计算（ArkTS接口）
- [消息摘要计算SHA3-256(C/C++)](references/消息摘要计算SHA3-256(C_C++).md) - SHA3-256摘要计算（C/C++接口）
- [消息摘要计算MD5(ArkTS)](references/消息摘要计算MD5(ArkTS).md) - MD5摘要计算（ArkTS接口）
- [消息摘要计算MD5(C/C++)](references/消息摘要计算MD5(C_C++).md) - MD5摘要计算（C/C++接口）

### 消息认证码

- [消息认证码计算介绍及算法规格](references/消息认证码计算介绍及算法规格.md) - 消息认证码算法介绍及支持的规格说明
- [消息认证码计算HMAC(ArkTS)](references/消息认证码计算HMAC(ArkTS).md) - HMAC消息认证码计算（ArkTS接口）
- [消息认证码计算HMAC(C/C++)](references/消息认证码计算HMAC(C_C++).md) - HMAC消息认证码计算（C/C++接口）
- [消息认证码计算CMAC(ArkTS)](references/消息认证码计算CMAC(ArkTS).md) - CMAC消息认证码计算（ArkTS接口）
- [消息认证码计算CMAC(C/C++)](references/消息认证码计算CMAC(C_C++).md) - CMAC消息认证码计算（C/C++接口）

### 对称加解密

- [使用AES对称密钥（GCM模式）加解密(ArkTS)](references/使用AES对称密钥（GCM模式）加解密(ArkTS).md) - AES-GCM对称加解密（ArkTS接口）
- [使用AES对称密钥（GCM模式）加解密(C/C++)](references/使用AES对称密钥（GCM模式）加解密(C_C++).md) - AES-GCM对称加解密（C/C++接口）
- [使用AES对称密钥（GCM模式）分段加解密(ArkTS)](references/使用AES对称密钥（GCM模式）分段加解密(ArkTS).md) - AES-GCM分段加解密（ArkTS接口）
- [使用AES对称密钥（GCM模式）分段加解密(C/C++)](references/使用AES对称密钥（GCM模式）分段加解密(C_C++).md) - AES-GCM分段加解密（C/C++接口）
- [使用AES对称密钥（ECB模式）加解密(ArkTS)](references/使用AES对称密钥（ECB模式）加解密(ArkTS).md) - AES-ECB对称加解密（ArkTS接口）
- [使用AES对称密钥（ECB模式）加解密(C/C++)](references/使用AES对称密钥（ECB模式）加解密(C_C++).md) - AES-ECB对称加解密（C/C++接口）
- [使用AES对称密钥（CCM模式）加解密(ArkTS)](references/使用AES对称密钥（CCM模式）加解密(ArkTS).md) - AES-CCM对称加解密（ArkTS接口）
- [使用AES对称密钥（CCM模式）加解密(C/C++)](references/使用AES对称密钥（CCM模式）加解密(C_C++).md) - AES-CCM对称加解密（C/C++接口）
- [使用AES对称密钥（CBC模式）加解密(ArkTS)](references/使用AES对称密钥（CBC模式）加解密(ArkTS).md) - AES-CBC对称加解密（ArkTS接口）
- [使用AES对称密钥（CBC模式）加解密(C/C++)](references/使用AES对称密钥（CBC模式）加解密(C_C++).md) - AES-CBC对称加解密（C/C++接口）
- [使用AES-WRAP算法对对称密钥加解密(ArkTS)](references/使用AES-WRAP算法对对称密钥加解密(ArkTS).md) - AES-WRAP密钥封装加解密（ArkTS接口）
- [使用AES-WRAP算法对对称密钥加解密(C/C++)](references/使用AES-WRAP算法对对称密钥加解密(C_C++).md) - AES-WRAP密钥封装加解密（C/C++接口）
- [使用SM4对称密钥（GCM模式）加解密(ArkTS)](references/使用SM4对称密钥（GCM模式）加解密(ArkTS).md) - SM4-GCM国密对称加解密（ArkTS接口）
- [使用SM4对称密钥（GCM模式）加解密(C/C++)](references/使用SM4对称密钥（GCM模式）加解密(C_C++).md) - SM4-GCM国密对称加解密（C/C++接口）
- [使用SM4对称密钥（GCM模式）分段加解密(ArkTS)](references/使用SM4对称密钥（GCM模式）分段加解密(ArkTS).md) - SM4-GCM分段加解密（ArkTS接口）
- [使用SM4对称密钥（GCM模式）分段加解密(C/C++)](references/使用SM4对称密钥（GCM模式）分段加解密(C_C++).md) - SM4-GCM分段加解密（C/C++接口）
- [使用SM4对称密钥（ECB模式）加解密(ArkTS)](references/使用SM4对称密钥（ECB模式）加解密(ArkTS).md) - SM4-ECB国密对称加解密（ArkTS接口）
- [使用SM4对称密钥（ECB模式）加解密(C/C++)](references/使用SM4对称密钥（ECB模式）加解密(C_C++).md) - SM4-ECB国密对称加解密（C/C++接口）
- [使用SM4对称密钥（CBC模式）加解密(ArkTS)](references/使用SM4对称密钥（CBC模式）加解密(ArkTS).md) - SM4-CBC国密对称加解密（ArkTS接口）
- [使用SM4对称密钥（CBC模式）加解密(C/C++)](references/使用SM4对称密钥（CBC模式）加解密(C_C++).md) - SM4-CBC国密对称加解密（C/C++接口）
- [使用3DES对称密钥加解密(ArkTS)](references/使用3DES对称密钥加解密(ArkTS).md) - 3DES对称加解密（ArkTS接口）
- [使用3DES对称密钥加解密(C/C++)](references/使用3DES对称密钥加解密(C_C++).md) - 3DES对称加解密（C/C++接口）
- [使用DES对称密钥（ECB模式）加解密(ArkTS)](references/使用DES对称密钥（ECB模式）加解密(ArkTS).md) - DES-ECB对称加解密（ArkTS接口）
- [使用DES对称密钥（ECB模式）加解密(C/C++)](references/使用DES对称密钥（ECB模式）加解密(C_C++).md) - DES-ECB对称加解密（C/C++接口）
- [使用ChaCha20对称密钥（Poly1305模式）加解密(ArkTS)](references/使用ChaCha20对称密钥（Poly1305模式）加解密(ArkTS).md) - ChaCha20-Poly1305加解密（ArkTS接口）
- [使用ChaCha20对称密钥（Poly1305模式）加解密(C/C++)](references/使用ChaCha20对称密钥（Poly1305模式）加解密(C_C++).md) - ChaCha20-Poly1305加解密（C/C++接口）
- [使用ChaCha20对称密钥加解密(ArkTS)](references/使用ChaCha20对称密钥加解密(ArkTS).md) - ChaCha20对称加解密（ArkTS接口）
- [使用ChaCha20对称密钥加解密(C/C++)](references/使用ChaCha20对称密钥加解密(C_C++).md) - ChaCha20对称加解密（C/C++接口）

### 非对称加解密

- [使用SM2非对称密钥加解密(ArkTS)](references/使用SM2非对称密钥加解密(ArkTS).md) - SM2国密非对称加解密（ArkTS接口）
- [使用SM2非对称密钥加解密(C/C++)](references/使用SM2非对称密钥加解密(C_C++).md) - SM2国密非对称加解密（C/C++接口）
- [使用SM2密文格式转换(ArkTS)](references/使用SM2密文格式转换(ArkTS).md) - SM2密文格式转换（ArkTS接口）
- [使用SM2密文格式转换(C/C++)](references/使用SM2密文格式转换(C_C++).md) - SM2密文格式转换（C/C++接口）
- [使用RSA非对称密钥（PKCS1模式）加解密(ArkTS)](references/使用RSA非对称密钥（PKCS1模式）加解密(ArkTS).md) - RSA PKCS1模式非对称加解密（ArkTS接口）
- [使用RSA非对称密钥（PKCS1模式）加解密(C/C++)](references/使用RSA非对称密钥（PKCS1模式）加解密(C_C++).md) - RSA PKCS1模式非对称加解密（C/C++接口）
- [使用RSA非对称密钥（PKCS1_OAEP模式）加解密](references/使用RSA非对称密钥（PKCS1_OAEP模式）加解密.md) - RSA PKCS1_OAEP模式非对称加解密
- [使用RSA非对称密钥分段加解密(ArkTS)](references/使用RSA非对称密钥分段加解密(ArkTS).md) - RSA分段非对称加解密（ArkTS接口）
- [使用RSA非对称密钥分段加解密(C/C++)](references/使用RSA非对称密钥分段加解密(C_C++).md) - RSA分段非对称加解密（C/C++接口）

### 密钥协商

- [密钥协商介绍及算法规格](references/密钥协商介绍及算法规格.md) - 密钥协商算法（ECDH、DH、X25519）介绍及规格说明
- [使用ECDH进行密钥协商(ArkTS)](references/使用ECDH进行密钥协商(ArkTS).md) - ECDH密钥协商（ArkTS接口）
- [使用ECDH进行密钥协商(C/C++)](references/使用ECDH进行密钥协商(C_C++).md) - ECDH密钥协商（C/C++接口）
- [使用DH进行密钥协商(ArkTS)](references/使用DH进行密钥协商(ArkTS).md) - DH密钥协商（ArkTS接口）
- [使用DH进行密钥协商(C/C++)](references/使用DH进行密钥协商(C_C++).md) - DH密钥协商（C/C++接口）
- [使用X25519进行密钥协商(ArkTS)](references/使用X25519进行密钥协商(ArkTS).md) - X25519密钥协商（ArkTS接口）
- [使用X25519进行密钥协商(C/C++)](references/使用X25519进行密钥协商(C_C++).md) - X25519密钥协商（C/C++接口）

### 密钥派生

- [密钥派生介绍及算法规格](references/密钥派生介绍及算法规格.md) - 密钥派生算法（PBKDF2、HKDF、SCRYPT、X963KDF）介绍及规格说明
- [使用PBKDF2进行密钥派生(ArkTS)](references/使用PBKDF2进行密钥派生(ArkTS).md) - PBKDF2密钥派生（ArkTS接口）
- [使用PBKDF2进行密钥派生(C/C++)](references/使用PBKDF2进行密钥派生(C_C++).md) - PBKDF2密钥派生（C/C++接口）
- [使用HKDF进行密钥派生(ArkTS)](references/使用HKDF进行密钥派生(ArkTS).md) - HKDF密钥派生（ArkTS接口）
- [使用HKDF进行密钥派生(C/C++)](references/使用HKDF进行密钥派生(C_C++).md) - HKDF密钥派生（C/C++接口）
- [使用SCRYPT进行密钥派生(ArkTS)](references/使用SCRYPT进行密钥派生(ArkTS).md) - SCRYPT密钥派生（ArkTS接口）
- [使用SCRYPT进行密钥派生(C/C++)](references/使用SCRYPT进行密钥派生(C_C++).md) - SCRYPT密钥派生（C/C++接口）
- [使用X963KDF进行密钥派生(ArkTS)](references/使用X963KDF进行密钥派生(ArkTS).md) - X963KDF密钥派生（ArkTS接口）
- [使用X963KDF进行密钥派生(C/C++)](references/使用X963KDF进行密钥派生(C_C++).md) - X963KDF密钥派生（C/C++接口）

### 安全随机数

- [安全随机数生成(ArkTS)](references/安全随机数生成(ArkTS).md) - 安全随机数生成（ArkTS接口）
- [安全随机数生成(C/C++)](references/安全随机数生成(C_C++).md) - 安全随机数生成（C/C++接口）
- [使用硬件熵源生成安全随机数(ArkTS)](references/使用硬件熵源生成安全随机数(ArkTS).md) - 基于硬件熵源的安全随机数生成（ArkTS接口）
- [使用硬件熵源生成安全随机数(C/C++)](references/使用硬件熵源生成安全随机数(C_C++).md) - 基于硬件熵源的安全随机数生成（C/C++接口）

### 常见问题

- [AES解密失败返回17630001](references/AES解密失败返回17630001.md) - AES解密失败错误码17630001的排查与解决方法
