* # Axios中文说明 
https://www.kancloud.cn/yunye/axios/234845

Axios 是一个基于 promise 的 HTTP 库，可以用在浏览器和 node.js 中。

## Usage:

This wrapper bind axios to Vue or this if you're using single file component.

**You can axios like this:**

    Vue.axios.get(api).then((response) => {
      console.log(response.data)
    })

    this.axios.get(api).then((response) => {
      console.log(response.data)
    })

    this.$http.get(api).then((response) => {
      console.log(response.data)
    })
## 拦截器
    // 添加请求拦截器
    axios.interceptors.request.use(function (config) {
        // 在发送请求之前做些什么
        return config;
      }, function (error) {
        // 对请求错误做些什么
        return Promise.reject(error);
      });

    // 添加响应拦截器
    axios.interceptors.response.use(function (response) {
        // 对响应数据做点什么
        return response;
      }, function (error) {
        // 对响应错误做点什么
        return Promise.reject(error);
      }); 