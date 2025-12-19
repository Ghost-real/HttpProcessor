# HttpProcessor
simple http processor for Linux/Unix environment

Features:
  - Http Digest Authentication
  - Compatable with Cookies
  - Single HTTP Connection Object & Seperate single HTTP Request Object

To compile and run, download all files to a folder named "src"
Compilation Command

gcc -ocalc src/*.c -lbsd -DDEBUG_HTTP

./calc <host> <port> <host:port>

./calc 127.0.0.1 8080 "127.0.0.1:8080"


Easily portable to any c application.
