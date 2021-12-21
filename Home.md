# 怎么提交pr

`dingtalk.go`文件里面已经对网络请求封装好了所以写起来会方便很多，下面从简单的 [创建用户](https://developers.dingtalk.com/document/app/user-information-creation) 说起

## 安装工具

### 代码格式化插件
```shell
go get -u mvdan.cc/gofumpt@latest
```

### 添加license插件

```shell
go get -u github.com/lsm-dev/license-header-checker/cmd/license-header-checker@v1.2.0
```

## 创建请求参数文件

在`request`目录下创建一个文件`create_user.go`，参数校验使用[validate](https://github.com/go-playground/validator)tag标记，可以参考已有的参数校验

## 创建响应文件

在`response`目录里面也创建一个文件`create_user.go`必须包含`Response`结构体

```go
type CreateUser struct {
Response
createUserResponse `json:"result"`
}

type createUserResponse struct {
UserId string `json:"userid"`
}
```

## 文件添加`license`

```shell
license-header-checker -v -a -r -i vendor,license-header-checker,tools ./header/license_header.txt . go
```

## 代码格式化

```shell
gofumpt -l -w .
```