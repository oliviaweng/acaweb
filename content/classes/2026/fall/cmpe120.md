---
title: "CMPE 120"
draft: false
---

## Computer Organization and Architecture

Welcome to CMPE 120!
We’re so happy to have you in this course.
Many of you have been writing programs for a couple of years now, and they have always run on computer hardware.
The cool part was that you were able to learn how to program without needing to think much about how the hardware executed your code.
But, at some point in your software engineering career, you will be confronted with the fact that some hardware is running your code---and _something_ is going wrong with the way they are interacting.
Not only does it impact your program, but also that of your colleagues!
Oh no!
This course will help demystify why this is happening and how to fix it, turning you into an even stronger software engineer.

Please read the [official course syllabus](https://sjsu.campusconcourse.com/view_syllabus?course_id=94553&public_mode=1) with all the grading information.

## Schedule

The current schedule is tentative and subject to change depending on how the class progresses.
Slides and assignments will be posted in the schedule below.
The classes listed as _(async)_ will not be held in-person.
They will instead be posted as recorded lectures on Canvas.

For the suggested reading, we will be using these textbooks:

- [Dive into Systems](https://diveintosystems.org/book/index.html) (DIS)
- [Patterson & Hennesy's Computer Organization and Design RISC-V Edition : The Hardware Software Interface](https://ebookcentral.proquest.com/lib/sjsu/detail.action?docID=7262682&pq-origsite=primo) (P&H) (Note: requires SJSU login / network access)

| Week | Date        | Lecture Topic                                                                                             | Homework                | Suggested Reading                        |
| ---- | ----------- | --------------------------------------------------------------------------------------------------------- | ----------------------- | ---------------------------------------- |
| 0    | Thu, Aug 20 | Introduction [[blank slides][26]; [sec01 slides][27]; [sec02 slides][28]]                                 | [HW0 out][25]           |                                          |
| 1    | Tue, Aug 25 | Intro to C & binary [[blank slides][29]; [slides1][30]; [demo1][31]; [slides2][32]; [demo2][33]]          |                         | [DIS 1.1 - 1.4][0]                       |
|      | Thu, Aug 27 | More binary & overflow [[blank slides][34]; [slides1][35]; [demo1][37]; [slides2][36]; [demo2][38]]       | HW0 due                 | [DIS 4.1 - 4.5][1]                       |
| 2    | Tue, Sep 1  | Binary wrap-up & strings _(async)_ [[blank slides][39]; [annotated slides][40]; [demo][41]]               |                         | [DIS 1.5][2]                             |
|      | Thu, Sep 3  | Unicode & bitwise operators _(async)_ [[blank slides][42]; [annotated slides][43]; [demo][44]]            | [HW1 out][45]           | [DIS 4.6][3]                             |
| 3    | Tue, Sep 8  | Intro to memory and pointers [[blank slides][46]; [slides1][47]; [demo1][48]; [slides2][49]; [demo2][50]] |                         | [DIS 2.1 - 2.3][4]                       |
|      | Thu, Sep 10 | Dynamic memory allocation [[blank slides][51]; [slides1][52]; [demo1][53]; [slides2][54]; [demo2][55]]    |                         | [DIS 2.4 - 2.5][5]                       |
| 4    | Tue, Sep 15 | Structs, linked lists [[blank slides][56]; [slides1][57]; [demo1][58]; [slides2][59]; [demo2][60]]        |                         | [DIS 1.6][6], [DIS 2.7][7]               |
|      | Thu, Sep 17 | Intro to ISA [[blank slides][61]; [slides1][62]; [slides2][63]]                                           | HW1 due; [HW2 out][64]  | [P&H 1.1 - 1.3][8], [P & H 2.1 - 2.3][9] |
| 5    | Tue, Sep 22 | ISA instructions; **HW1 quiz** [[blank slides][65]; [slides1][66]; [slides2][67]]                         |                         | [P&H 2.7][10], [DIS 3.1 - 3.2][11]       |
|      | Thu, Sep 24 | Control flow & gdb [[blank slides][68]; [slides1][69]; [slides2][70]]                                     |                         | [P&H 2.8][12]                            |
| 6    | Tue, Sep 29 | More control flow [[blank slides][71]; [slides1][72]; [slides2][73]]                                      |                         | [P&H 2.8][12]                            |
|      | Thu, Oct 1  | Amdahl's law [[blank slides][74]; [slides1][75]; [slides2][76]]                                           | HW2 due; [HW3 out][77]  | [P&H 1.6 - 1.7][13] [P&H 1.10][14]       |
| 7    | Tue, Oct 6  | Performance equation ; **HW2 quiz** [[blank slides][78]; [slides1][79]; [slides2][80]]                    |                         |                                          |
|      | Thu, Oct 8  | Single cycle processor & midterm review [[blank slides][81]; [slides1][82]; [slides2][83]]                |                         | [P&H 4.1, 4.3 - 4.4][15]                 |
| 8    | Tue, Oct 13 | **MIDTERM EXAM**                                                                                          |                         |                                          |
|      | Thu, Oct 15 | Pipelining [[slides][84]]                                                                                 | HW3 due; [HW4 out][85]  | [P&H 4.5 - 4.6][16]                      |
| 9    | Tue, Oct 20 | Pipelining; **HW3 quiz** [[blank slides][86]; [slides1][87]; [slides2][88]]                               |                         | [P&H 4.7][17]                            |
|      | Thu, Oct 22 | Pipelining [[blank slides][89]; [slides1][90]; [slides2][91]]                                             |                         |                                          |
| 10   | Tue, Oct 27 | Speculation [[blank slides][92]; [slides1][93]; [slides2][94]]                                            |                         | [P&H 4.8][18]                            |
|      | Thu, Oct 29 | Speculation [[blank slides][95]; [slides1][96]; [slides2][97]]                                            |                         |                                          |
| 11   | Tue, Nov 3  | Cache design [[blank slides][98]; [slides1][99]; [slides2][100]]                                          |                         | [P&H 5.1 - 5.3][19]                      |
|      | Thu, Nov 5  | Cache design [[blank slides][101]; [slides1][102]; [slides2][103]]                                        | HW4 due; [HW5 out][104] |                                          |
| 12   | Tue, Nov 10 | Caches and your programs; **HW4 quiz** [[blank slides][105]; [slides1][106]; [slides2][107]]              |                         | [P&H 5.4][20]                            |
|      | Thu, Nov 12 | Virtual memory & paging [[blank slides][108]; [slides1][109]; [slides2][110]]                             |                         | [P&H 5.7][21]                            |
| 13   | Tue, Nov 17 | Virtual memory & paging [[blank slides][111]; [annotated][112]]                                           |                         |                                          |
|      | Thu, Nov 19 | Virtual memory & paging [[blank slides][113]; [slides1][114]; [slides2][115]]                             | HW5 due                 |                                          |
| 14   | Tue, Nov 24 | Virtual memory & paging [[blank slides][116]; [annotated][117]]                                           |                         |                                          |
|      | Thu, Nov 26 | NO CLASS - Happy Thanksgiving!                                                                            |                         |                                          |
| 15   | Tue, Dec 1  | Superscalar, Multicore; **HW5 quiz** [[blank slides][118]; [slides1][119]; [slides2][120]]                |                         | [P&H 4.10][22] [P&H 6.2, 6.4][23]        |
|      | Thu, Dec 3  | Multicore [[blank slides][121]; [slides1][122]; [slides2][123]]                                           |                         | [P&H 6.3, 6.6][24]                       |
| 16   | Thu, Dec 10 | **FINAL EXAM - SEC 01**                                                                                   |                         |                                          |
| 17   | Tue, Dec 15 | **FINAL EXAM - SEC 02**                                                                                   |                         |                                          |

Many parts of this course are thanks to Leo Porter and Pat Pannuto.

[0]: https://diveintosystems.org/book/C1-C_intro/getting_started.html
[1]: https://diveintosystems.org/book/C4-Binary/bases.html
[2]: https://diveintosystems.org/book/C1-C_intro/arrays_strings.html
[3]: https://diveintosystems.org/book/C4-Binary/bitwise.html
[4]: https://diveintosystems.org/book/C2-C_depth/scope_memory.html
[5]: https://diveintosystems.org/book/C2-C_depth/dynamic_memory.html
[6]: https://diveintosystems.org/book/C1-C_intro/structs.html
[7]: https://diveintosystems.org/book/C2-C_depth/structs.html
[8]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=28&c=RVBVQg
[9]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=99&c=RVBVQg
[10]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=124&c=RVBVQg
[11]: https://diveintosystems.org/book/C3-C_debug/gdb.html
[12]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=129&c=RVBVQg
[13]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=55&c=RVBVQg
[14]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=73&c=RVBVQg
[15]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=281&c=RVBVQg
[16]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=301&c=RVBVQg
[17]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=321&c=RVBVQg
[18]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=329&c=RVBVQg
[19]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=390&c=RVBVQg
[20]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=410&c=RVBVQg
[21]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=429&c=RVBVQg
[22]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=340&c=RVBVQg
[23]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=530&c=RVBVQg
[24]: https://ebookcentral.proquest.com/lib/sjsu/reader.action?docID=7262682&ppg=534&c=RVBVQg
[25]: /assignments/2026/fall/cmpe120/hw0.pdf
[26]: /lectures/2026/fall/cmpe120/lecture1-blank.pdf
[27]: /lectures/2026/fall/cmpe120/lecture1-1030-annot.pdf
[28]: /lectures/2026/fall/cmpe120/lecture1-0130-annot.pdf
[29]: /lectures/2026/fall/cmpe120/lecture2-blank.pdf
[30]: /lectures/2026/fall/cmpe120/lecture2-1030-annot.pdf
[31]: /lectures/2026/fall/cmpe120/demo1_s1.c
[32]: /lectures/2026/fall/cmpe120/lecture2-0130-annot.pdf
[33]: /lectures/2026/fall/cmpe120/demo1_s2.c
[34]: /lectures/2026/fall/cmpe120/lecture3-blank.pdf
[35]: /lectures/2026/fall/cmpe120/lecture3-1030-annot.pdf
[36]: /lectures/2026/fall/cmpe120/lecture3-0130-annot.pdf
[37]: /lectures/2026/fall/cmpe120/demo2_s1.c
[38]: /lectures/2026/fall/cmpe120/demo2_s2.c
[39]: /lectures/2026/fall/cmpe120/lecture4.pdf
[40]: /lectures/2026/fall/cmpe120/lecture4-annot.pdf
[41]: /lectures/2026/fall/cmpe120/demo3.c
[42]: /lectures/2026/fall/cmpe120/lecture5.pdf
[43]: /lectures/2026/fall/cmpe120/lecture5-annot.pdf
[44]: /lectures/2026/fall/cmpe120/demo4.c
[45]: /assignments/2026/fall/cmpe120/hw1.pdf
[46]: /lectures/2026/fall/cmpe120/lecture6-blank.pdf
[47]: /lectures/2026/fall/cmpe120/lecture6-1030-annot.pdf
[48]: /lectures/2026/fall/cmpe120/demo5_s1.c
[49]: /lectures/2026/fall/cmpe120/lecture6-0130-annot.pdf
[50]: /lectures/2026/fall/cmpe120/demo5_s2.c
[51]: /lectures/2026/fall/cmpe120/lecture7-blank.pdf
[52]: /lectures/2026/fall/cmpe120/lecture7-1030-annot.pdf
[53]: /lectures/2026/fall/cmpe120/demo6_s1.c
[54]: /lectures/2026/fall/cmpe120/lecture7-0130-annot.pdf
[55]: /lectures/2026/fall/cmpe120/demo6_s2.c
[56]: /lectures/2026/fall/cmpe120/lecture8-blank.pdf
[57]: /lectures/2026/fall/cmpe120/lecture8-1030.pdf
[58]: /lectures/2026/fall/cmpe120/demo7_s1.c
[59]: /lectures/2026/fall/cmpe120/lecture8-0130.pdf
[60]: /lectures/2026/fall/cmpe120/demo7_s2.c
[61]: /lectures/2026/fall/cmpe120/lecture9-blank.pdf
[62]: /lectures/2026/fall/cmpe120/lecture9-1030.pdf
[63]: /lectures/2026/fall/cmpe120/lecture9-0130.pdf
[64]: /assignments/2026/fall/cmpe120/hw2.pdf
[65]: /lectures/2026/fall/cmpe120/lecture10-blank.pdf
[66]: /lectures/2026/fall/cmpe120/lecture10-1030.pdf
[67]: /lectures/2026/fall/cmpe120/lecture10-0130.pdf
[68]: /lectures/2026/fall/cmpe120/lecture11-blank.pdf
[69]: /lectures/2026/fall/cmpe120/lecture11-1030.pdf
[70]: /lectures/2026/fall/cmpe120/lecture11-0130.pdf
[71]: /lectures/2026/fall/cmpe120/lecture12-blank.pdf
[72]: /lectures/2026/fall/cmpe120/lecture12-1030.pdf
[73]: /lectures/2026/fall/cmpe120/lecture12-0130.pdf
[74]: /lectures/2026/fall/cmpe120/lecture13-blank.pdf
[75]: /lectures/2026/fall/cmpe120/lecture13-1030.pdf
[76]: /lectures/2026/fall/cmpe120/lecture13-0130.pdf
[77]: /assignments/2026/fall/cmpe120/hw3.pdf
[78]: /lectures/2026/fall/cmpe120/lecture14-blank.pdf
[79]: /lectures/2026/fall/cmpe120/lecture14-1030.pdf
[80]: /lectures/2026/fall/cmpe120/lecture14-0130.pdf
[81]: /lectures/2026/fall/cmpe120/lecture15-blank.pdf
[82]: /lectures/2026/fall/cmpe120/lecture15-1030.pdf
[83]: /lectures/2026/fall/cmpe120/lecture15-0130.pdf
[84]: /lectures/2026/fall/cmpe120/lecture16.pdf
[85]: /assignments/2026/fall/cmpe120/hw4.pdf
[86]: /lectures/2026/fall/cmpe120/lecture17-blank.pdf
[87]: /lectures/2026/fall/cmpe120/lecture17-1030.pdf
[88]: /lectures/2026/fall/cmpe120/lecture17-0130.pdf
[89]: /lectures/2026/fall/cmpe120/lecture18-blank.pdf
[90]: /lectures/2026/fall/cmpe120/lecture18-1030.pdf
[91]: /lectures/2026/fall/cmpe120/lecture18-0130.pdf
[92]: /lectures/2026/fall/cmpe120/lecture19-blank.pdf
[93]: /lectures/2026/fall/cmpe120/lecture19-1030.pdf
[94]: /lectures/2026/fall/cmpe120/lecture19-0130.pdf
[95]: /lectures/2026/fall/cmpe120/lecture20-blank.pdf
[96]: /lectures/2026/fall/cmpe120/lecture20-1030.pdf
[97]: /lectures/2026/fall/cmpe120/lecture20-0130.pdf
[98]: /lectures/2026/fall/cmpe120/lecture21-blank.pdf
[99]: /lectures/2026/fall/cmpe120/lecture21-1030.pdf
[100]: /lectures/2026/fall/cmpe120/lecture21-0130.pdf
[101]: /lectures/2026/fall/cmpe120/lecture22-blank.pdf
[102]: /lectures/2026/fall/cmpe120/lecture22-1030.pdf
[103]: /lectures/2026/fall/cmpe120/lecture22-0130.pdf
[104]: /assignments/2026/fall/cmpe120/hw5.pdf
[105]: /lectures/2026/fall/cmpe120/lecture23-blank.pdf
[106]: /lectures/2026/fall/cmpe120/lecture23-1030.pdf
[107]: /lectures/2026/fall/cmpe120/lecture23-0130.pdf
[108]: /lectures/2026/fall/cmpe120/lecture24-blank.pdf
[109]: /lectures/2026/fall/cmpe120/lecture24-1030.pdf
[110]: /lectures/2026/fall/cmpe120/lecture24-0130.pdf
[111]: /lectures/2026/fall/cmpe120/lecture25-blank.pdf
[112]: /lectures/2026/fall/cmpe120/lecture25-annot.pdf
[113]: /lectures/2026/fall/cmpe120/lecture26-blank.pdf
[114]: /lectures/2026/fall/cmpe120/lecture26-1030.pdf
[115]: /lectures/2026/fall/cmpe120/lecture26-0130.pdf
[116]: /lectures/2026/fall/cmpe120/lecture27-blank.pdf
[117]: /lectures/2026/fall/cmpe120/lecture27-annot.pdf
[118]: /lectures/2026/fall/cmpe120/lecture28-blank.pdf
[119]: /lectures/2026/fall/cmpe120/lecture28-1030.pdf
[120]: /lectures/2026/fall/cmpe120/lecture28-0130.pdf
[121]: /lectures/2026/fall/cmpe120/lecture29-blank.pdf
[122]: /lectures/2026/fall/cmpe120/lecture29-1030.pdf
[123]: /lectures/2026/fall/cmpe120/lecture29-0130.pdf
