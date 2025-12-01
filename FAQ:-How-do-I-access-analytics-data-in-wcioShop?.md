# FAQ: How do I access analytics data in wcioShop?
wcioShop does not include any built-in analytics tools, and there are currently no plans to add native analytics support. Implementing a complete analytics system is a large standalone project, and existing dedicated solutions already provide far better functionality and flexibility.

Instead of integrating analytics directly into the core, the goal is to keep wcioShop lightweight and focused on its primary purpose.

## Planned Convenience Feature

There is a concept for a minimal, optional integration:

If the domain where wcioShop is installed has a subdomain named analytics., and that subdomain serves any content, the system will automatically add a shortcut link inside the /admin panel.

This allows administrators to conveniently access their external analytics dashboard directly from the shop backend, without requiring any embedded analytics functionality.

## Recommended Analytics Solution

For privacy, compliance, and control reasons, it is recommended to use a self-hosted Matomo instance as your analytics platform.

## Why Matomo?
* Fully open-source
* GDPR-friendly by design
* Your data stays on your own server
* Avoids legal and administrative issues that come with third-party hosted analytics
* Works independently and integrates well with any external system, including wcioShop

Self-hosting your analytics helps you avoid unnecessary complexity and ensures that customer and visitor data remains under your control.