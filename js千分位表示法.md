```javascript
'use strict';

var num1 = 456;
var num2 = "12345678";
var num3 = '1234';
var num4 = '12345.12.23';
var num5 = 20;

//转化成数组, 上次有人和我说用取模搞不了？
function fn1(num) {
    var arr = num.toString().split('.');
    var n = arr[0].split('').reverse();
    var res = [];

    n.forEach(function(k, i) {
        if (i !== 0 && i % 3 === 0) {
            res.push(',')
        }
        res.push(k)
    })

    var str = res.reverse().join('');
    if (arr[1]) {
        str += '.' + arr[1]
    }
    return str;
}

// 直接对字符串，我还是取模搞！！谁说搞不了的！！！！
function fn2(num) {
    var arr = num.toString().split('.')
    var n = arr[0];

    var res = [],
        len = n.length - 1,
        counter = 0;

    for (var i = len; i >= 0; i--) {

        if (counter !== 0 && counter % 3 === 0) {
            res.unshift(',')
        }
        res.unshift(n.charAt(i))

        counter++;
    }

    var str = res.join('');
    if (arr[1]) {
        str += '.' + arr[1]
    }

    return str;
}


//用String提供的操作方法
function fn3(num) {
    var arr = num.toString().split('.');
    var n = arr[0];

    var res = [];

    while (n.length > 3) {
        res.unshift(',' + n.slice(-3));
        n = n.substr(0, n.length - 3);
    }
    if (n) {
        res.unshift(n);
    }

    var str = res.join('');
    if (arr[1]) {
        str += '.' + arr[1]
    }

    return str;
}

//复杂的正则不会，就简单的用正则从后往前匹配
function fn4(num) {
    var arr = num.toString().split('.');
    var n = arr[0];

    var reg = /\d{3}$/;
    var res = [],
        counter = 0;

    while (reg.test(n)) {
        var last = RegExp.lastMatch;

        if (n === last) {
            res.unshift(counter === 0 ? n : ',' + n)
            n = '';
            break;
        } else {
            res.unshift(',' + last);
            n = RegExp.leftContext;
        }
        counter++;
    }

    if (n) {
        res.unshift(n)
    }

    var str = res.join('');
    if (arr[1]) {
        str += '.' + arr[1]
    }

    return str;
}

//网上提供的思路，补齐3的整数位，这样正则我也会搞了！！

function fn5(num) {
    var arr = num.toString().split('.')
    var n = arr[0];

    var m = n.length % 3;

    switch (m) {
        case 1:
            n = '00' + n;
            break;
        case 2:
            n = '0' + n;
            break;
    }

    n = n.replace(/(\d{3})/g, '$1,').replace(/^0{0,2}/, '').replace(/,$/, '')


    return arr[1] ? n + '.'+ arr[1] : n

}

//终极正则，暂时手写搞不定啰
function fn6(num){

	return num.toString().replace(/(\d)(?=(\d{3})+($|\.))/g , '$1,')
}



console.log(fn1(num1), '|', fn2(num1), '|', fn3(num1), '|', fn4(num1), '|', fn5(num1), '|', fn6(num1))
console.log(fn1(num2), '|', fn2(num2), '|', fn3(num2), '|', fn4(num2), '|', fn5(num2), '|', fn6(num2))
console.log(fn1(num3), '|', fn2(num3), '|', fn3(num3), '|', fn4(num3), '|', fn5(num3), '|', fn6(num3))
console.log(fn1(num4), '|', fn2(num4), '|', fn3(num4), '|', fn4(num4), '|', fn5(num4), '|', fn6(num4))
console.log(fn1(num5), '|', fn2(num5), '|', fn3(num5), '|', fn4(num5), '|', fn5(num5), '|', fn6(num5))



````