# femboyvpn 🌐✨

**femboyvpn** — это легковесный асинхронный Swift API-клиент для взаимодействия с `femboyvpn.connecto.lol`, поддерживающий авторизацию (Email и Telegram), управление тарифами, биллингом и реферальной системой через `async/await`.

## ✨ Особенности
- Полный цикл авторизации (Email/верификация и Telegram Auth).
- Встроенная реферальная программа с начислением 20% от оплат рефералов.
- Управление подписками, тарифами и платежами.
- Кроссплатформенность (iOS, macOS, Linux).

## 💸 Партнёрская программа
Передавайте реферальный код в параметр `ref` при регистрации через `getCode(email:password:ref:)` или `loginByTelegramLink(ref:)`:
* **Другу:** +7 дней к первой покупке подписки.
* **Вам:** 20% с денежной оплаты его подписок.
* **Бонусы:** возможность перевода на основной баланс (без возможности возврата обратно).
* **Статистика:** метод `getMyReferrals()`.

## 📦 Установка (Swift Package Manager)
```swift
dependencies: [
    .package(url: "https://github.com/l0v3m0n3y/femboyvpn", branch: "main"),
]
```

## 🚀 Быстрый старт
```swift
import Foundation
import femboyvpn

let femboy = femboyVpn()

Task {
    do {
        let tariffs = try await femboy.getTarifs()
        let codeResponse = try await femboy.getCode(email: "user@example.com", password: "pwd", ref: "REF_CODE")
        let tgAuth = try await femboy.loginByTelegramLink(ref: "REF_CODE")
        let login = try await femboy.login(email: "user@example.com", password: "pwd")
        let profile = try await femboy.getMe()
    } catch {
        print(error.localizedDescription)
    }
}
```

 Полный список методов API и подробную документацию можно найти в репозитории.
