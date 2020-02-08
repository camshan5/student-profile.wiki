### [Creating a Simple Server](https://teamtreehouse.com/library/creating-a-simple-server)

Node.js APIs Used

*  [http.createServer](https://nodejs.org/api/http.html#http_http_createserver_requestlistener) 
*  [response.writeHead](https://nodejs.org/api/http.html#http_response_writehead_statuscode_statusmessage_headers) 
*  [response.write](https://nodejs.org/api/http.html#http_response_write_chunk_encoding_callback) 
*  [response.end](https://nodejs.org/api/http.html#http_response_end_data_encoding_callback) 
*  [setInterval](https://nodejs.org/api/timers.html#timers_setinterval_callback_delay_arg) 


### Killing processes

First find the process.

```shell
$ ps -aux
```

Second kill the process.

```shell
$ kill -9 <process id/PID from ps>
```

Using -9 sends a signal to the process to kill immediately. It can’t be ignored by the process and the process can’t do any clean up. Use wisely. You can read more  [here](https://www.linux.com/learn/intro-to-linux/2017/5/how-kill-process-command-line) .

### Leet Speak

Leet speak is used in "hacking" or programming circles where letters are substituted with numbers. The term leet comes from the word elite and can be written as l33t or 1337. Sometimes in code samples you may see 1337 being used.
