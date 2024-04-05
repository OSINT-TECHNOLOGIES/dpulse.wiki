| Error code  | Type of error | Possible fixes | 
| ---------- | ------------- | ------------- | 
| Error #001  | Import error | This error occurs when requirements are not installed. Try to use setup.py or requirements.txt file to install all requirements | 
| Error #002 | Sqlite3 error |  |
| Error #003 | No CFG error | This error occurs when config.txt file located not in DPULSE directory. You need to put config.txt in DPULSE directory |
| Error #004 | Request error | This error occurs when target is unreachable for DPULSE crawler. You may try to use VPN, proxy, restart your internet connection. If nothing helps, wait about an hour or two |
| Error #005 | Report creation error | This error occurs when DPULSE can't interact with project template, Jinja2 or wkhtmltopdf. Be sure that report_template.html located in DPULSE directory, wkhtmltopdf is installed and also located in DPULSE directory in separate folder  |
| Error #006 | DB location error | This error occurs when DPULSE can't locate |