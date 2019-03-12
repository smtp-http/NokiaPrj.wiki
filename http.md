# websocket API 定义
The API is based on HTTP protocol JSON RPC, whose request method must be POST. Its URL is：/ and the Content-Type is：application/json

#### Request

    * method: method，String
    * params: parameters，Array
    * id: Request id, Integer

#### Response

    * result: Json object，null for failure
    * error: Json object，null for success，non-null for failure

        1. code: error code
        2. message: error message

    * id: Request id, Integer

General error code:

    1. invalid argument
    2. internal error
    3. service unavailable
    4. method not found
    5. service timeout

## 协议：