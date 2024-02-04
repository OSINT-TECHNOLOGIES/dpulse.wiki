## Dorking settings

Dorking settings is a part of the configuration file that contains general Google Dorking parameters that affect initialization and execution of the Google Dorking automatic search.

| Parameter  | How it affects DPULSE | Values |
| ---------- | ------------- | -------------|
| sleep-interval  | Pauses Google Dorking requests query for a specified amount of seconds after each request to Google to prevent your IP address from being blocked by Google  | int; >=0 |
| timeout | Specifies the maximum waiting time for a Google request response. If Google doesn't respond within the specified time, a requests.exceptions.Timeout exception will be thrown. This helps to control DPULSE execution time of your code | int; >= 0|

## Dorking queries

Dorking settings is a part of the configuration file that contains Google Dorks. The "{}" character is equivalent to resource's address which will be researched with Google Dorking, so you necessarily should past this character in your Dorks. 

| Regular Dork  | DPULSE-style Dork |
| ---------- | ------------- |
| link: "example.com" | link: "{}"  |
| site:domain.com filetype:pdf | site:{} filetype:pdf |

