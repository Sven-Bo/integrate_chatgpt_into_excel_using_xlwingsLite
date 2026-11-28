# The Easiest Way to Use ChatGPT in Excel!

Learn how to use ChatGPT in Excel **without paying for Microsoft Copilot**.  
This step-by-step tutorial shows you how to create your own AI-powered Excel functions using **xlwings lite**.  
No need to install Python. No coding required. Just copy, paste, and start using your custom ChatGPT function in Excel today.



## Updated November 2026
OpenAI shuts down the GPT-4o snapshots behind `gpt-4o` on January 14, 2027, so the code in the workbook now uses **gpt-6-luna**, the replacement OpenAI recommends.
- `MODEL = "gpt-6-luna"`
- gpt-6-luna is a reasoning model, so the `TEMPERATURE` setting is gone. `REASONING_EFFORT = "low"` keeps answers fast and cheap for short cell prompts. Raise it to `"medium"` or `"high"` for harder tasks.
- The video still shows `gpt-4o` and `temperature`. If you copied that code into your own workbook, make the same two changes.



## 🎥 Video Tutorial (coming soon!)
[![YouTube Video](https://img.youtube.com/vi/XXX/0.jpg)](https://youtu.be/XXX)



## 📥 Download the Excel File

Use the exact file I showed in the video, including all the code and formulas.  
Click below to download it:

[![Download Excel File](https://img.shields.io/badge/⬇️%20Download--green?style=for-the-badge)](https://github.com/Sven-Bo/integrate_chatgpt_into_excel_using_xlwingsLite/raw/refs/heads/main/xlwings_lite__openai_integration.xlsx)



## ✅ Features

- Create custom AI formulas in Excel using `=askai` and `=askai_list`
- Send selected cell ranges to ChatGPT and get responses directly in your spreadsheet
- Run Python code inside Excel—even if Python isn't installed
- Use scripts to send data to OpenAI and insert results into new sheets
- Supports dynamic prompts and ranges for flexible use cases



## ⚙️ How It Works

1. Open Excel and go to the **Home** tab → click on **Add-ins**
2. Search for **xlwings lite** and click **Add**
3. In the task pane, paste the provided Python code
4. Get your OpenAI API key from [https://platform.openai.com/account/api-keys](https://platform.openai.com/account/api-keys)
5. Paste the API key into the designated input field in Excel
6. Use the formulas:
   - `=askai(prompt, range)` for a single result
   - `=askai_list(prompt, range)` for multi-row or multi-column outputs



## 📦 Extras

I've also included a script that sends Excel data to OpenAI and inserts the result into a new sheet.  
You can tweak the prompt, code, or input however you like.

Looking for something more permanent?  
Try my own Excel add-in called **MyToolBelt**: [https://pythonandvba.com/mytoolbelt](https://pythonandvba.com/mytoolbelt)  
It works across all workbooks and has extra features. (Windows only

## Connect with Me
- **YouTube:** [CodingIsFun](https://youtube.com/c/CodingIsFun)
- **Website:** [PythonAndVBA](https://pythonandvba.com)
- **LinkedIn:** [Sven Bosau](https://www.linkedin.com/in/sven-bosau/)
- **Contact:** [Get in Touch](https://pythonandvba.com/contact)
## 📬 Feedback & Collaboration
If you have ideas, feedback, or want to collaborate, reach out at contact@pythonandvba.com.  
![Logo](https://www.pythonandvba.com/banner-img)
