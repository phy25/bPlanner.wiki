# Schedule changes workflow

The type of schedule change is indicated in the change item id.

- 补: schedule addition (I)
- 换: changes of location/teacher (ID)
- 调: changes of schedule time (ID)
- 停: schedule cancellation (D)

"换" and "调" should be treated as the same kind of things.

We parsed them into two parts: Insertion and deletion. And we process the original timetable according to them, which means we only need to delete and add schedule.

When dealing with insertion, you have to merge them into existing lessons as new schedules or teacher changes, instead of making duplicate lessons.

When all schedules of a lesson are deleted, keep that lesson as a "practice lesson". It stills counts in the credit, anyway.

During the process, we use "hash" to compare between lessons and schedules. As the output info is not enough, sometimes we have to guess... The current hashing algorithm is intended for comparing between one person's lessons in one term, or duplication may happen.

# Changes processing

Remember: Changes usually take effect on the __original__ timetable (changes will not take effect on changed schedule).

## Merged lessons

> (Appeared in ONE table)
>
> 调0043	经济学基础	tutor2(国际教育学院)周4第1节连续2节{第5-19周}/良乡2-A501	tutor2(国际教育学院)周4第6节连续2节{第5-19周}/良乡2-A206	2015-09-25-11-28
>
> 调0044	经济学基础	tutor2(国际教育学院)周4第3节连续2节{第5-19周}/良乡2-A501	tutor2(国际教育学院)周4第8节连续2节{第5-19周}/良乡2-A206	2015-09-25-11-31

Merged lessons (2 lessons -> 4 lessons) may be changed seperately. Thus lesson changes should be applied before merging by us.

## Multiple changes

> (Appeared in ONE table)
>
> 调0133	线性代数B	石靖(数学学院)周5第6节连续2节{第7-7周}/良乡2-A504	石靖(数学学院)周7第11节连续2节{第7-7周}/良乡2-A504	2015-10-22-14-27
>
> 换0022	线性代数B	石靖(数学学院)周5第6节连续2节{第6-15周}/良乡2-A504	石靖(数学学院)周5第6节连续2节{第6-15周}/良乡2-A305	2015-10-12-15-34

Original schedule in the change specification won't change because of previous changes. This may be tricky, and you have to save a original status (hash) of lesson schedule to correctly handle. That means every "change" is associated with the original schedule, and in a "change" total lesson duration will not be modified.

## Filling missing info

As schedule changes don't contain lesson category, lesson code and lesson credit, we have to fill them with original timetable's data if we need them.

And sometimes (sometimes!) you will get null location with "换" changes. It depends.

> 换0121	无线传感器网络	礼欣(计算机学院)周3第3节连续2节{第16-16周}/中322	张子剑(计算机学院)周3第3节连续2节{第16-16周}/	2015-12-11-10-24

If __other infomation has changed__ (like the teacher), just fill the location from the origin.

> 换0039	C语言基础	徐劲祥(机电学院)周4第6节连续2节{第6-13周}/良乡1-206	徐劲祥(机电学院)周4第6节连续2节{第6-13周}/	2015-04-21-14-19

However I have seen teachers who use "换" to remove location infomation only, to remind students go to the lab rather than return to the previous classroom. In this situation, don't fill the location.