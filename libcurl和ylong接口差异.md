|参数                     |描述                                   |ylong                                          |libcurl  |
|----------               |-------                                |----------                                     |---------|
|CURLOPT_ACCEPT_ENCODING  |可接受的encoding,比如"br,gzip,deflate" |ylong_http/src/h3/qpack/table.rs               |-        |
|CURLOPT_CAINFO           |设置CA证书路径                         |set_ca_file                                    |-        |
|CURLOPT_CONNECTTIMEOUT_MS|连接超时时间，默认是300000             |connect_timeout                                |-        |
|CURLOPT_COOKIEFILE       |设置cookie文件                         |set-cookie                                     |-        |
|CURLOPT_CUSTOMREQUEST    |支持http的其他方法，如delete等         |ylong_http/src/h3/qpack/table.rs               |-        |
|CURLOPT_FOLLOWLOCATION   |设置为1的时候表示接受所有的重定向      |NA                                             |-        |
|CURLOPT_HEADERDATA       |header中回调函数的参数                 |NA                                             |-        |
|CURLOPT_HEADERFUNCTION   |header中的回调函数                     |NA                                             |-        |
|CURLOPT_HTTPHEADER       |发送header头                           |ylong_http/src/headers.rs                      |-        |
|CURLOPT_HTTPPROXYTUNNEL  |设置为1的时候，所有的http请求都通过代理|ylong_http_client/src/sync_impl/connector.rs   |-        |
|CURLOPT_HTTP_VERSION     |设置http version                       |ylong_http/src/h1/request/encoder.rs           |-        |
|CURLOPT_NOBODY           |设置为1的时候，不返回body              |NA                                             |-        |
|CURLOPT_NOPROGRESS       |设置为1的时候，不显示进度条            |NA                                             |-        |
|CURLOPT_NOPROXY          |设置特定的网址不使用代理               |ylong_http_client/src/util/proxy.rs            |-        |
|CURLOPT_NOSIGNAL         |不使用signal                           |NA                                             |-        |
|CURLOPT_POST             |设置为1的时候，使用POST请求            |ylong_http/src/h3/qpack/table.rs               |-        |
|CURLOPT_POSTFIELDS       |以字符串的形式，传递post的参数         |ok                                             |-        |
|CURLOPT_POSTFIELDSIZE    |post参数的长度                         |ok                                             |-        |
|CURLOPT_PROXY            |传递proxy参数                          |proxy.rs                                       |-        |
|CURLOPT_PROXYPORT        |proxy的端口                            |proxy.rs                                       |-        |
|CURLOPT_PROXYTYPE        |proxy类型                              |NA                                             |-        |
|CURLOPT_PROXYUSERPWD     |proxy的用户名密码                      |NA                                             |-        |
|CURLOPT_SSL_VERIFYHOST   |设置为2的时候，强制检查连接的主机      |ylong_http_client/src/util/c_openssl/adapter.rs|-        |
|CURLOPT_SSL_VERIFYPEER   |设置非0的时候，检查对端的证书          |ylong_http_client/src/util/c_openssl/ffi/ssl.rs|-        |
|CURLOPT_TIMEOUT_MS       |                                       |                                               |-        |
|CURLOPT_URL              |                                       |                                               |-        |
|CURLOPT_USERAGENT        |                                       |                                               |-        |
|CURLOPT_VERBOSE          |                                       |                                               |-        |
|CURLOPT_WRITEDATA        |                                       |                                               |-        |
|CURLOPT_WRITEFUNCTION    |                                       |                                               |-        |
|CURLOPT_XFERINFODATA     |                                       |                                               |-        |
|CURLOPT_XFERINFOFUNCTION |                                       |                                               |-        |

