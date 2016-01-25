# Types of schedule changes

The type of schedule change is indicated in the change item id.

- 补：
- 换：location
- 调：
- 停：

# Changes processing

Changes usually take effect on the original timetable (changes will not take effect on changed schedule). Thus in the following example, such changes can appear at the same time.

> 调0043	经济学基础	tutor2(国际教育学院)周4第1节连续2节{第5-19周}/良乡2-A501	tutor2(国际教育学院)周4第6节连续2节{第5-19周}/良乡2-A206	2015-09-25-11-28
>
> 调0044	经济学基础	tutor2(国际教育学院)周4第3节连续2节{第5-19周}/良乡2-A501	tutor2(国际教育学院)周4第8节连续2节{第5-19周}/良乡2-A206	2015-09-25-11-31

Merged lessons (2 lessons -> 4 lessons) may be changed seperately. Thus lesson changes should be applied before merging.

> 调0133	线性代数B	石靖(数学学院)周5第6节连续2节{第7-7周}/良乡2-A504	石靖(数学学院)周7第11节连续2节{第7-7周}/良乡2-A504	2015-10-22-14-27
>
> 换0022	线性代数B	石靖(数学学院)周5第6节连续2节{第6-15周}/良乡2-A504	石靖(数学学院)周5第6节连续2节{第6-15周}/良乡2-A305	2015-10-12-15-34

Original schedule in the change specification won't change because of previous changes. This may be tricky, and you have to save a original status (hash) of lesson schedule to correctly handle. That means every "change" is associated with the original schedule, and in a "change" total lesson duration will not be modified.

We parsed changes into two parts: Insertion and deletion.