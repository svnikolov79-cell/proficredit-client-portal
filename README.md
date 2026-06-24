# ProfiCredit — Клиентска зона (прототип)

Интерактивен HTML прототип на клиентския портал (CL Zone, Phase 3) за вече
одобрени/активни клиенти на ProfiCredit Bulgaria.

- **Entry:** `index.html` (напълно самостоятелен — inline CSS/JS, inline SVG икони)
- **Единствена външна зависимост:** Google Fonts (Lato), зарежда се през CDN
- **Hosting:** статичен сайт на Vercel (без build стъпка)

## Локален преглед

Отвори `index.html` директно в браузъра (двоен клик), или:

```powershell
npx serve .
```

## Съдържание

Кликаем прототип с phone frame и toolbar навигация. Login (Azure B2C —
Microsoft + имейл/парола) → Dashboard с опции: финализиране на одобрен кредит,
нова заявка със self-contained калкулатор, текущи задължения + плащане през
web POS, и история/документи/профил. Поток за подписване:
Approved → Collect → iDenfy → Wait → Sign request → Enter code → Sign progress → Success.

> Прототип за вътрешен преглед (МКТ / ИТ). Не е production код.
