# Issues with `xscjcx.aspx`

## Viewstate

`__VIEWSTATE` should be fetched at the first GET request in order to use it at POST requests (specifing term), and it is user dependent (should be treated as a cookie).

It seems that there is no need to modify it later.

And if you wonder the differences between GET and POST, GET automatically returns scores of the term whose lessons can be selected (sometimes it is not the current term, but the next term). POST returns the term that you specify in the params.

## Different kinds of request

- `btn_xq=%D1%A7%C6%DA%B3%C9%BC%A8` returns term score
- `btn_xn=%D1%A7%C6%DA%B3%C9%BC%A8` returns year score
- `btn_zcj=%D1%A7%C6%DA%B3%C9%BC%A8` returns summary score

When there are duplicate scores of the same lessons in the response, only the highest score will be returned.

You can parse the response type in the element `#lbl_bt` using this regex: `/(([0-9\-]+)学年(第(\d)学期)?|在校)学习成绩/`

## Space characters

Some unique space characters may appear in the table. To remove them using normal `\s` regex is not enough.

Currently I am using `/[\x{00a0}\x{200b}\s]+/u` (syntax may be different in other languages) and it works fine.