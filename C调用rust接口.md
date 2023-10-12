### 1. 创建一个cargo项目
```shell
cargo new my_curl_wrapper
```
### 2. 修改Cargo.toml，依赖libc，生成c动态库
```toml
[package]
name = "my_curl_wrapper"
version = "0.1.0"
edition = "2021"

[lib]
name = "my_curl_wrapper"
crate-type = ["cdylib"]

[dependencies]
libc = "0.2"

```
### 3. 在src下新建一个lib.rs
```rust
extern crate libc;
use libc::c_void;

pub type CURL = c_void;

#[repr(C)]
pub struct MyObject {
    pub value: i32,
}

#[no_mangle]
pub extern "C" fn curl_easy_init() -> *mut CURL {
    let my_object = Box::new(MyObject { value: 42 });
    Box::into_raw(my_object) as *mut CURL
}
```

### 4. 构建rust，生成的so在target/debug目录下
```
cargo build
```
![image](https://github.com/benqhdri/curl/assets/80582089/a2f1d3c5-e6ba-4738-915a-ec892b31c762)

### 5. 创建对应的my_curl_wrapper.h文件
```c
typedef struct {
  int value;
} CURL;

CURL *curl_easy_init();
```

### 6. 编写c测试代码
```c
#include <stdio.h>
#include "my_curl_wrapper.h"

int main() {
    CURL *obj = curl_easy_init();
    if (obj) {
        printf("MyObject created with value: %d\n", obj->value);
    } else {
        printf("Failed to create MyObject.\n");
    }
    return 0;
}
```

### 7. 运行结果
![image](https://github.com/benqhdri/curl/assets/80582089/5017081c-30f8-43ba-9488-51263379c5e9)
