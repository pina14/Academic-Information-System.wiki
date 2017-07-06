# [Phase 3 Requirements](https://github.com/isel-leic-ls/1617-2-common/wiki/phase3)

In this phase the application should be able to run in the browser but at this moment it will only be on the programmer computer meaning in the computer were the application is running using the localhost. At this moment the response's contents can use the text/plain, text/html and application/json formats and all of the formats can be saved in a file and this file when its extension is .html the file will be automatically open by a browser.

It was, as well, added a new command LISTEN / that initiates the HTTP server in the TCP port passed as an argument. This command must be used so that the application can be used in the browser.

To be able to "travel" through all the commands in the browser every get commands received a link to the initial page in the application and some of them include a link to another get command. In this way the user can see all the tables in the dataBase without the need to write a comand in the browser url.