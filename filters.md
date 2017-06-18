# wan
在main.js文件中定义过滤器


`Vue.filter("wan",function (value) {`
    `if(value){`
        `var wan=value.toString();`
        `return wan.substr(0,wan.length-4)+"万"`
    `}`

    `return value`
`})`


实现对播放量实现使用xxx万的格式来表示