# 🎮 Nintendo Switch Deals Automation

### 🤖 Power Automate Desktop | RPA | Web Scraping

An automated **Nintendo Switch game deal tracker** built using
**Microsoft Power Automate Desktop (PAD)**.

The automation extracts game listings, filters results based on a
user-defined maximum price, exports matching games to Excel,
and sends an HTML-formatted email report through Outlook.

---

## ✨ Key Features

- 🌐 **Web Scraping:** Extracts Nintendo Switch game deals.
- 💰 **Price Filtering:** Finds games below your specified budget.
- 📄 **Excel Automation:** Saves matching games and prices.
- 📧 **Email Automation:** Sends formatted HTML email reports.
- 🔄 **Pagination:** Processes multiple pages automatically.
- 🧩 **Reusable Subflows:** Separates automation into modules.
- ⚠️ **Error Handling:** Handles failures and displays error messages.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **Power Automate Desktop** | RPA development |
| **Microsoft Edge** | Browser automation |
| **Microsoft Excel** | Data storage |
| **Microsoft Outlook** | Email reporting |
| **HTML** | Email formatting |

---

## 🚀 How It Works

1. **Enter your preferences**
   - Maximum game price
   - Number of pages to process
   - Sender and recipient email addresses

2. **Launch browser**
   - Opens the target website.
   - Waits for the page to load.

3. **Extract game listings**
   - Scrapes game information.
   - Processes multiple pages.
   - Filters games by price.

4. **Export results**
   - Saves matching games to Excel.

5. **Send email report**
   - Generates an HTML table.
   - Sends the results through Outlook.

---

## 📂 Project Structure

- `Main Flow.txt` — Main automation workflow
- `Subflow_WaitForLaunchBrowser.txt` — Browser initialization
- `Subflow_GetPageDetails.txt` — Data extraction
- `Subflow_CleanAds.txt` — Advertisement handling
- `Subflow_EmailExcel.txt` — Email automation
- `Subflow_ShowFailedMessage.txt` — Error handling

---

## 🎯 Skills Demonstrated

**Robotic Process Automation (RPA)** |
**Web Automation** |
**Data Extraction** |
**Excel Integration** |
**Workflow Design** |
**Error Handling**

---

## 👨‍💻 About This Project

This project was developed as part of my journey in
**RPA and Software Automation Development**.

It demonstrates how repetitive browser-based tasks can be
automated using reusable workflows, structured data processing,
and integration with Microsoft applications.
