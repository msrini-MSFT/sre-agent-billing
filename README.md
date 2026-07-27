# Azure SRE Agent · Billing Toolkit

Interactive tools to make sense of **Azure Agent Units (AAUs)**, always-on vs. active flow,
model rate cards, and monthly spending limits for
[Azure SRE Agent](https://learn.microsoft.com/en-us/azure/sre-agent/overview).

## 🌐 Live site

Once GitHub Pages finishes provisioning, the site will be live at:

**https://msrini-msft.github.io/sre-agent-billing/**

## 📄 What's inside

| Page | What it is |
| --- | --- |
| [`index.html`](index.html) | Landing page — the three cards below |
| [`animated-explainer.html`](animated-explainer.html) | 9-scene visual walk-through of the AAU billing model with animations and keyboard navigation |
| [`budget-calculator.html`](budget-calculator.html) | Interactive calculator — sliders for agents, hours, task mix, model choice → live AAU cap recommendation |
| [`best-practices.html`](best-practices.html) | Nine ranked cost-optimization strategies, anti-patterns to avoid, and a 30-minute governance checklist |
| [`styles.css`](styles.css) | Shared Azure-themed dark styling |

## 🧮 What the calculator computes

- **Always-on flow**: `agents × 4 AAU/hour × hours_per_month`
- **Active flow** per task type (Quick question · Incident investigation · Full remediation)
  using the docs' token profiles and per-model AAU rates
- **Recommended monthly AAU cap** = active flow × (1 + safety buffer %)
- Optional `$ per AAU` conversion if you know your contract rate

## 🔗 Sources

Everything here is grounded in the official docs:

- [Pricing & billing for Azure SRE Agent](https://learn.microsoft.com/en-us/azure/sre-agent/pricing-billing)
- [Overview of Azure SRE Agent](https://learn.microsoft.com/en-us/azure/sre-agent/overview)
- [Azure pricing calculator — SRE Agent](https://azure.microsoft.com/pricing/details/sre-agent/)

## ⚠️ Disclaimer

Not an official Microsoft product page. Rates and quotas can change — always verify against the
docs and the Azure pricing calculator before making decisions.

## 🖥️ Run locally

Just double-click `index.html`, or serve the folder with any static server:

```powershell
# from the repo root
python -m http.server 8080
# or
npx serve .
```

Then browse to <http://localhost:8080/>.
