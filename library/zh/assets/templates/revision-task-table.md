# 修订任务表

一行一个关注点。状态是对稿件的陈述，不是对回复信的陈述。

| 编号 | 审稿人 | 关注点 | 关注轴 | 策略 | 状态 | 所需输入 | 预期产出 | 是否阻塞回复 |
|---|---|---|---|---|---|---|---|---|
| T1 | | | | | | | | |

## 策略

**接受并补**：acknowledge_and_correct、clarify_existing_content、add_textual_explanation、add_reference、add_method_detail、add_statistical_analysis、add_robustness_analysis、add_control、add_experiment、add_validation_dataset、provide_data_or_code。

**收缩主张**：moderate_claim、change_terminology、restructure_figure、move_content_to_supplement、withdraw_claim。

**不同意或上交**：explain_infeasibility、respectfully_disagree、request_editor_adjudication、defer_to_future_work。

## 状态

DONE（修改稿中可见）· DRAFTED（只在回复信里）· TODO_TEXT · TODO_ANALYSIS · TODO_EXPERIMENT · TODO_AUTHOR_CONFIRM · NOT_FEASIBLE · PROPOSED_DISAGREEMENT。

## 规则

- 选能回答反对意见的最小动作。
- 先处理阻塞行，它们决定回复日期。
- 每条 DONE 都记录位置：节、图、panel、句。
