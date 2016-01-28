# Issues with `xskbcx.aspx`

## Viewstate

`__VIEWSTATE` should be fetched at the first GET request in order to use it at the next POST request (specifing term), and it is user dependent (should be treated as a cookie).

It seems that there is no need to modify it later.

And if you wonder the differences between GET and POST, GET automatically returns the current term's lessons. POST returns the term that you specify in the params.

## Space characters

Some unique space characters may appear in the table. To remove them using normal `\s` regex is not enough.

Currently I am using `/[\x{00a0}\x{200b}\s]+/u` (syntax may be different in other languages) and it works fine.

## Table's null row

In some situations, the schedule table will generate one or more null row. The program should correctly ignore this (before handling it, strip spaces using regex above).

> This may happen because the system is removing duplicate records. Thus in other APIs you may meet those "hidden" records, and the system may handle these situations differently in different sections.

## None-schedule lessons

Just keep in mind that this kind exists and they still have credits. :smiley:

# Schedule text

Parsing schedule text is the most difficult part of understanding how the system works.

The format of the schedule text may differ in different parts of the system.

- 周三第8,9,10节{第8-8周};周三第8,9,10节{第10-10周};周三第8,9,10节{第12-12周};周三第8,9,10节{第14-14周};周三第8,9,10节{第16-16周} | (in another field) 良乡理学楼B栋406;良乡理学楼B栋406;良乡理学楼B栋406;良乡理学楼B栋406;良乡理学楼B栋406
- 周2第11节连续3节{第18-18周双周}/良乡1-206

But generally speaking, the system only supports "Start time + lesson length" and "Start week + duration (+ odd/even weeks)". Don't worry that one schedule is discontinuous, because this is impossible, and they will use multiple schedules to express. 

> NOTE: However in terms of schedule changes, __the weeks__ in schedule may become discontinuous because the two are not in the same mechanism. If we don't touch __the lesson length__ before merging schedule changes, the lesson length won't have discontinuous issue (like existing lesson time 3-5, cancel lesson 4), and I believe teachers won't do that.

Let's see some refering regex:

- `/第((\d+),.*?(\d+))(小)?节/` - pay attention to "小"
- `/第(\d+)-(\d+)周([双周|单周])?/u` - the system used to display visual table in two rows of "odd weeks" and "even weeks", and this is why it exists. However at present, it seems that the administrators prefer to use single weeks instead of specifing odd/even weeks. But we should **actually** support this format anyway.

In my design, one `lesson` may have some `schedule`s. One `schedule` refers to a specific time in a week, and a specific location. One `schedule` may have many weeks (week numbers that this schedule applies to), which are stored in an array.

For better processing schedules, you can do these below. These examples really exist in the system.

## Merge schedule's weeks

For example, when we see these:

> 周三第8,9,10节{第8-8周};周三第8,9,10节{第10-10周};周三第8,9,10节{第12-12周};周三第8,9,10节{第14-14周};周三第8,9,10节{第16-16周}

we should merge them into `周三第8,9,10节{第8,10,12,14,16周}`.

## Merge schedule's lesson length

For example, when we see these:

> 周三第6,7节{第1-8周};周三第8,9节{第1-8周}

we should merge them into `周三第6,7,8,9节{第1-8周}`. Of course this may bring problems to automatically understanding the schedule. Just remember this exists and we have treated the schedule this way.