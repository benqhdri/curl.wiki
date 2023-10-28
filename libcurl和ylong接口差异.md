|参数                     |描述                                                      |ylong                                          |libcurl  |
|----------               |-------                                                   |----------                                     |---------|
|CURLOPT_ACCEPT_ENCODING  |允许服务器指定压缩编码的首选项，以减少传输数据的大小。    |ylong_http/src/h3/qpack/table.rs               |-        |
|CURLOPT_CAINFO           |设置用于SSL证书验证的CA证书文件的路径。                   |set_ca_file                                    |-        |
|CURLOPT_CONNECTTIMEOUT_MS|设置连接超时时间（以毫秒为单位），                        |connect_timeout                                |-        |
|CURLOPT_COOKIEFILE       |指定用于保存和加载HTTPcookie的文件名。                    |set-cookie                                     |-        |
|CURLOPT_CUSTOMREQUEST    |允许自定义HTTP请求方法，例如PUT或DELETE。                 |ylong_http/src/h3/qpack/table.rs               |-        |
|CURLOPT_FOLLOWLOCATION   |启用或禁用HTTP重定向跟随。                                |NA                                             |-        |
|CURLOPT_HEADERDATA       |用户定义的数据指针，用于处理接收的HTTP头数据。            |NA                                             |-        |
|CURLOPT_HEADERFUNCTION   |用于处理接收的HTTP头的回调函数。                          |NA                                             |-        |
|CURLOPT_HTTPHEADER       |允许设置自定义的HTTP头信息。                              |ylong_http/src/headers.rs                      |-        |
|CURLOPT_HTTPPROXYTUNNEL  |启用或禁用HTTP代理隧道。                                  |ylong_http_client/src/sync_impl/connector.rs   |-        |
|CURLOPT_HTTP_VERSION     |设置HTTP协议版本，例如HTTP/1.0或HTTP/1.1。                |ylong_http/src/h1/request/encoder.rs           |-        |
|CURLOPT_NOBODY           |设置为1时，仅获取HTTP响应头，不获取响应主体。             |NA                                             |-        |
|CURLOPT_NOPROGRESS       |禁用或启用进度条回调。                                    |NA                                             |-        |
|CURLOPT_NOPROXY          |设置不使用代理服务器的主机名。                            |ylong_http_client/src/util/proxy.rs            |-        |
|CURLOPT_NOSIGNAL         |阻止使用信号处理中断操作。                                |NA                                             |-        |
|CURLOPT_POST             |启用HTTPPOST请求。                                        |ylong_http/src/h3/qpack/table.rs               |-        |
|CURLOPT_POSTFIELDS       |设置POST请求的数据。                                      |ok                                             |-        |
|CURLOPT_POSTFIELDSIZE    |设置POST请求数据的大小。                                  |ok                                             |-        |
|CURLOPT_PROXY            |设置代理服务器的地址。                                    |proxy.rs                                       |-        |
|CURLOPT_PROXYPORT        |设置代理服务器的端口号。                                  |proxy.rs                                       |-        |
|CURLOPT_PROXYTYPE        |设置代理服务器的类型，如HTTP或SOCKS。                     |NA                                             |-        |
|CURLOPT_PROXYUSERPWD     |设置代理服务器的用户名和密码。                            |NA                                             |-        |
|CURLOPT_SSL_VERIFYHOST   |设置是否验证SSL证书的主机名。                             |ylong_http_client/src/util/c_openssl/adapter.rs|-        |
|CURLOPT_SSL_VERIFYPEER   |设置是否验证SSL证书的可信性。                             |ylong_http_client/src/util/c_openssl/ffi/ssl.rs|-        |
|CURLOPT_TIMEOUT_MS       |设置超时时间（以毫秒为单位），用于整个操作的最大允许时间。|ok                                             |-        |
|CURLOPT_URL              |设置要访问的URL。                                         |ok                                             |-        |
|CURLOPT_USERAGENT        |设置HTTP请求中的用户代理标识。                            |ok                                             |-        |
|CURLOPT_VERBOSE          |启用或禁用libcurl的详细调试输出。                         |NA                                             |-        |
|CURLOPT_WRITEDATA        |用户定义的数据指针，用于处理接收的HTTP主体数据。          |NA                                             |-        |
|CURLOPT_WRITEFUNCTION    |用于处理接收的HTTP主体数据的回调函数。                    |NA                                             |-        |
|CURLOPT_XFERINFODATA     |用户定义的数据指针，用于处理数据传输信息。                |NA                                             |-        |
|CURLOPT_XFERINFOFUNCTION |用于处理数据传输信息的回调函数。                          |NA                                             |-        |

