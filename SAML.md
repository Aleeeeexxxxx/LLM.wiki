[我眼中的SAML (Security Assertion Markup Language)-CSDN博客](https://blog.csdn.net/weixin_30546189/article/details/96772542?spm=1001.2101.3001.6650.3&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7Ebaidujs_baidulandingword%7ECtr-3-96772542-blog-114839749.235%5Ev43%5Epc_blog_bottom_relevance_base5&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7Ebaidujs_baidulandingword%7ECtr-3-96772542-blog-114839749.235%5Ev43%5Epc_blog_bottom_relevance_base5&utm_relevant_index=6)

# 将Oauth2 和 SAML 结合使用

将 OAuth 2.0 和 SAML 结合使用的场景通常涉及复杂的企业级单点登录（SSO）解决方案。这里有一种常见的组合使用场景，通常用于实现跨组织的身份验证和授权。这种组合利用 SAML 进行身份验证，并使用 OAuth 2.0 进行授权。

## 场景描述
假设我们有一个企业应用程序（客户端）需要访问一个受保护的资源服务器，而用户的身份信息由企业的 SAML 身份提供者（IdP）管理。我们希望通过 SAML 进行用户身份验证，并使用 OAuth 2.0 来授权对资源服务器的访问。

## 流程步骤
用户访问客户端应用：

用户在浏览器中访问客户端应用。
客户端应用发现用户未认证，重定向用户到 SAML 身份提供者进行身份验证。
客户端生成 SAML 请求：

客户端应用生成一个 SAML 认证请求，并将用户重定向到 SAML 身份提供者（IdP）。
用户在 SAML IdP 进行身份验证：

用户在 SAML IdP 上进行身份验证（例如输入用户名和密码）。
SAML IdP 验证用户身份后生成一个 SAML 响应。
SAML IdP 返回 SAML 响应：

SAML IdP 将 SAML 响应发送回客户端应用的断言消费者服务（Assertion Consumer Service, ACS）。
SAML 响应包含用户的身份信息和认证状态。
客户端处理 SAML 响应：

客户端应用验证 SAML 响应的有效性（例如签名验证）。
客户端应用提取用户身份信息，并创建本地会话。
客户端应用请求 OAuth 2.0 访问令牌：

客户端应用使用提取的用户身份信息生成一个 OAuth 2.0 授权请求，并重定向用户到 OAuth 2.0 授权服务器。
授权请求可以包含 SAML 断言（Assertion）作为额外的身份验证凭证。
用户在 OAuth 2.0 授权服务器授权：

用户已经在 SAML IdP 认证，OAuth 2.0 授权服务器可以直接信任 SAML 断言并生成授权码。
OAuth 2.0 授权服务器将授权码重定向回客户端应用。
客户端应用交换授权码获取访问令牌：

客户端应用将授权码与客户端凭证一起发送到 OAuth 2.0 授权服务器的令牌端点。
OAuth 2.0 授权服务器验证授权码和客户端凭证，颁发访问令牌（Access Token）。
客户端应用使用访问令牌访问资源服务器：

客户端应用使用获取的访问令牌请求资源服务器上的受保护资源。
资源服务器验证访问令牌的有效性并返回受保护的资源。