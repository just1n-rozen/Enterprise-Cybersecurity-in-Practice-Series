# Enterprise Cybersecurity in Practice · 企業資安實戰

I write about the questions that come up when I test security tools. What access does a product need? How can I tell whether a policy is working? Where do I look when the results surprise me?

我把測試資安產品時遇到的問題整理成實作文章，記錄如何審查權限、驗證防護效果，以及在結果不如預期時，從哪裡開始排查。

## Series index · 系列目錄

| # | Topic · 主題 | English | 繁體中文 |
| --- | --- | --- | --- |
| 01 | Microsoft 365 email security and app permissions · Microsoft 365 第三方郵件防護導入與權限審查 | [Summary](#microsoft-365-email-security) | [iT邦幫忙全文](https://ithelp.ithome.com.tw/articles/10426194) |

<!-- Copy the next row into the table when a new article is published.
| 02 | English title · 中文標題 | [Article](EN_URL) | [iT邦幫忙全文](ZH_URL) |
-->

## English summaries

### Microsoft 365 email security

**01 · Barracuda Email Protection · 28 Dec 2026**

Why would an email security app ask to write files across SharePoint sites when I only wanted to test one mailbox?

Several Barracuda services share one Microsoft app registration, so the consent screen can include permissions for features outside the test. The screen alone doesn’t tell me which feature would write to SharePoint or what data it would retain. Those are questions I’d ask the vendor before approving access.

The walkthrough covers three checks for the initial deployment. Measuring how well the product detects fraud requires separate email tests.

1. **Review access.** Compare the permissions on the consent screen with the grants recorded in Microsoft Entra. Choosing one test mailbox doesn’t automatically limit the app’s access to it.
2. **Verify coverage.** Look up the test mailbox and check its `Protected` status. A license count alone can’t tell you which mailbox is covered.
3. **Check what happens after detection.** Review the domain’s operating mode and policies. In reporting mode, a flagged message can remain in the inbox. The walkthrough also shows where to start investigating in Incident Response.

[閱讀中文原文 · Microsoft 365 第三方郵件防護導入與權限審查 — 以 Barracuda Email Protection 為例](https://ithelp.ithome.com.tw/articles/10426194)
