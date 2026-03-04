## 1

在develop user story skill中，目前流程中是不是没有review这个过程？需要在写完代码后，测试之前，使用新建sub-agent，进行两次review，然后再进入测试。请修改skill

## 2

在tdd-task skill中，目前流程中是不是没有review这个过程？需要在每次写完这轮代码后，测试之前，使用新建sub-agent，进行一次review，然后再进入测试。请修改skill

## 3

在develop user story skill中，和tdd-task skill 中，目前是不是没有说明对DoD需要标记？请加入对子任务的DoD行进验证并标记为完成的要求。

## 4
使用 writing-skill 这个skill，编写一个writing-agile-plan skill，保存在writing-agile-plan中。要求writing-agile-plan skill 包括但不限于下面几条内容，具体内容，请
  按敏捷开发的实际最佳实践编写。
  1、这个skill 参考reference/superpowers/skills/writing-plan中的开发计划的skill，借鉴他的优秀规划，前提设置。将这个写开发计划的skill，改写成我们需要的敏捷开发计划的skill。
  2、writing-agile-plan skill中，需要明确，计划需要分成Sprint，开发任务拆解成user story，分配到sprint中去，顺序要符合逻辑。
  3、writing-agile-plan skill中，需要明确user story的编写规范：sprint 中的 user story必须按照user-story-template.md模型编写。docs/user-story-template.md作为这个skill的资源文件。
  4、writing-agile-plan skill中，需要明确，每个sprint一个单独md文件。writing-agile-plan skill完成后，保存到writing-agile-plan这个目录中。


  最后，writing-agile-plan skill完成后，保存到writing-agile-plan这个目录中。

## 5

阅读 writing-plans/SKILL.md，看看还有什么值得借鉴的地方吗？比如下面这段，可以合理的吸收吗?
Write comprehensive implementation plans assuming the engineer has zero context for our codebase and questionable taste. Document everything they need to know: which files to touch for each task, code, testing, docs they might need to check, how to test it. Give them the whole plan as bite-sized tasks. DRY. YAGNI. TDD. Frequent commits.

Assume they are a skilled developer, but know almost nothing about our toolset or problem domain. Assume they don't know good test design very well.

## 6

codex: writing-test-cases skill, 写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。请修改writing-test-cases skill，符合这个要求。

## 7

opus: writing-test-cases skill, 写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。专家已经对writing-test-cases skill进行了修改和git提交，符合这个要求。请检查git的提交，查看是否有什么问题、遗漏，如果有，请完善。

## 8

gemini: writing-test-cases skill, 写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。专家已经对writing-test-cases skill进行了修改和git提交，符合这个要求。请检查git的提交，查看是否有什么问题、遗漏，如果有，请完善。

## 9

codex: writing-test-cases skill, 写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。专家已经对writing-test-cases skill进行了修改和git提交，符合这个要求。请检查git的提交，查看是否有什么问题、遗漏，如果有，请完善。

## 10

codex: 专家补充了一个参考文档，reference/testcase-discuss.md。请仔细阅读文档，对比writing-test-cases skill, 如果有什么值得借鉴的地方， 有值得补充的字段，如果有，请完善writing-test-cases skill。同时不要偏离这个要求：写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。

## 11

opus: 专家补充了一个参考文档，reference/testcase-discuss.md。请仔细阅读文档，对比writing-test-cases skill, 如果有什么值得借鉴的地方， 有值得补充的字段，如果有，请完善writing-test-cases skill。同时不要偏离这个要求：写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。

## 12

gemini: 专家补充了一个参考文档，reference/testcase-discuss.md。请仔细阅读文档，对比当前版本的writing-test-cases skill, 如果有什么值得借鉴的地方， 有值得补充的字段专家已经过个要求，进行了完善和提交。可以从git log中查看修改。如果还有需要完善的地方，请完善writing-test-cases skill。同时不要偏离这个要求：写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。

## 14

opus: 专家补充了一个参考文档，reference/testcase-discuss.md。请仔细阅读文档，对比当前版本的writing-test-cases skill, 如果有什么值得借鉴的地方， 有值得补充的字段专家已经过个要求，进行了完善和提交。可以从git log中查看修改。如果还有需要完善的地方，请完善writing-test-cases skill。同时不要偏离这个要求：写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。

## 15

codex: 专家补充了一个参考文档，reference/testcase-discuss.md。请仔细阅读文档，对比当前版本的writing-test-cases skill, 如果有什么值得借鉴的地方， 有值得补充的字段专家已经过个要求，进行了完善和提交。可以从git log中查看修改。如果还有需要完善的地方，请完善writing-test-cases skill。同时不要偏离这个要求：写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。

## 16

gemini: 专家补充了一个参考文档，reference/testcase-discuss.md。请仔细阅读文档，对比当前版本的writing-test-cases skill, 如果有什么值得借鉴的地方， 有值得补充的字段专家已经过个要求，进行了完善和提交。可以从git log中查看修改。如果还有需要完善的地方，请完善writing-test-cases skill。同时不要偏离这个要求：写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。

## 17

opus: 专家补充了一个参考文档，reference/testcase-discuss.md。请仔细阅读文档，对比当前版本的writing-test-cases skill, 如果有什么值得借鉴的地方， 有值得补充的字段专家已经过个要求，进行了完善和提交。可以从git log中查看修改。如果还有需要完善的地方，请完善writing-test-cases skill。同时不要偏离这个要求：写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。

## 19

codex: 专家补充了一个参考文档，reference/testcase-discuss.md。请仔细阅读文档，对比当前版本的writing-test-cases skill, 如果有什么值得借鉴的地方， 有值得补充的字段专家已经过个要求，进行了完善和提交。可以从git log中查看修改。如果还有需要完善的地方，请完善writing-test-cases skill。同时不要偏离这个要求：写sprint的test case时，sprint中的User story，如果是只是针对一个user story的test case,那么应该放到TC-USxx.md单独文件中。如果是跨user story的，sprint 范围内的测试用例，才放到TC-sprint-xx.md中。

## 20
我计划彻底改写现在的writing-test-case skill。摒弃现在的思路，使用全新的思路。新思路的指导文件，放在writing-test-cases/references/test-case-arrange.md 文件中。
测试用例的模板，采用writing-test-cases/assets/templates/test-case-template.md。测试用途的组织和形式，都按照writing-test-cases/references/test-case-arrange.md的指导。同时改造EXEC-sprint-template.md，使得这个是面对功能模块，而不是面对sprint。
请按这个要求，彻底改写writing-test-case skill。

## 21
codex: 现在的writing-agile-plan skill，当项目已经有一些sprint，进行新增功能时，写sprint会重新开始编号。请增加约束，如果已经有了以前的sprint，那么新的sprint应该和以前的sprint放在一个目录，编号继续增  加，而不是重新开始编号。sprint中的user story，TASK的编号，都要延续之前的编号，不能重新开始编号。修改 writing-agile-plan skill, 增加这个约束。

## 22
codex: 当前工作目录下skills/writing-agile-plan skill，专家进行了修改，修改原因是：当项目已经有一些sprint，进行新增功能时，写sprint会重新开始编号。现在专家增加了约束，如果已经有了以前的sprint，那么新的sprint应该和以前的sprint放在一个目录，编号继续增加，而不是重新开始编号。sprint中的user story，TASK的编号，都要延续之前的编号，不能重新开始编号。可以从git log中看到做了哪些修改。请对这些修改进行review，检查有没有什么遗漏，不严谨，不合理，错误的地方，如果有，请进行完善。完成后，进行git commit提交。


