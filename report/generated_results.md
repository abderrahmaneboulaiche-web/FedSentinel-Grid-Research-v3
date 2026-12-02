# FedSentinel-Grid v3 — generated results summary (FULL)

- seeds: [42, 123, 2026]
- runs recorded: 676

> هذا الملف يُولَّد آلياً من الجداول. الأرقام صالحة فقط للإعداد المذكور أعلاه (FAST_MODE لا يصلح استنتاجاً علمياً).

## 1_best_centralized
| dataset   | label_type         | setting     | partition   | algorithm   | model             | variant   |   val_pr_auc |   pr_auc |   roc_auc |     f1 |   val_f1 |   comm_total_MB |   rounds_to_conv |   seconds |   n_seeds |
|:----------|:-------------------|:------------|:------------|:------------|:------------------|:----------|-------------:|---------:|----------:|-------:|---------:|----------------:|-----------------:|----------:|----------:|
| London    | synthetic_injected | Centralized | Pooled      | Centralized | TCNAttention      |           |       0.523  |   0.4855 |    0.7203 | 0.4606 |   0.4975 |               0 |              nan |   32.9055 |         3 |
| London_d  | synthetic_injected | Centralized | Pooled      | Centralized | DenseAE           |           |       0.641  |   0.5631 |    0.7495 | 0.4998 |   0.5997 |               0 |              nan |    0.9393 |         3 |
| SGCC      | real_customer      | Centralized | Pooled      | Centralized | MambaClassifier   |           |       0.3449 |   0.3381 |    0.7628 | 0.3834 |   0.383  |               0 |              nan |  395.758  |         3 |
| SGCC      | synthetic_injected | Centralized | Pooled      | Centralized | GaussianLatentEBM |           |       0.4456 |   0.4442 |    0.7523 | 0.5462 |   0.5492 |               0 |              nan |   20.5511 |         3 |
| UCI       | synthetic_injected | Centralized | Pooled      | Centralized | LSTMAE            |           |       0.7474 |   0.7236 |    0.8656 | 0.694  |   0.6937 |               0 |              nan |   22.9629 |         3 |
| UCI_d     | synthetic_injected | Centralized | Pooled      | Centralized | DenseAE           |           |       0.6994 |   0.6899 |    0.8139 | 0.6282 |   0.6676 |               0 |              nan |    0.6607 |         3 |

## 2_best_federated
| dataset   | label_type         | setting   | partition   | algorithm              | model           | variant            |   val_pr_auc |   pr_auc |   roc_auc |     f1 |   val_f1 |   comm_total_MB |   rounds_to_conv |   seconds |   n_seeds |
|:----------|:-------------------|:----------|:------------|:-----------------------|:----------------|:-------------------|-------------:|---------:|----------:|-------:|---------:|----------------:|-----------------:|----------:|----------:|
| London    | synthetic_injected | Federated | NonIID      | FedProx                | TCNAE           |                    |       0.5228 |   0.452  |    0.7257 | 0.4557 |   0.4891 |         43.7279 |          17.6667 |   30.9684 |         3 |
| SGCC      | real_customer      | Federated | IID         | FederatedRFEnsemble    | RandomForest    | FedRF_ensemble_raw |       0.2917 |   0.3066 |    0.7681 | 0.3429 |   0.3392 |          2.9176 |           1      |  nan      |         3 |
| SGCC      | synthetic_injected | Federated | NonIID      | FedAvg                 | DenseAE         |                    |       0.4324 |   0.4326 |    0.7515 | 0.5536 |   0.558  |         23.7793 |          17      |   10.9691 |         3 |
| UCI       | synthetic_injected | Federated | IID         | FederatedScoreEnsemble | IsolationForest | FedISE_mean        |       0.4904 |   0.4933 |    0.7771 | 0.514  |   0.5153 |          1.8928 |           1      |  nan      |         3 |

## 3_best_IID
| dataset   | label_type         | setting   | partition   | algorithm              | model           | variant                   |   val_pr_auc |   pr_auc |   roc_auc |     f1 |   val_f1 |   comm_total_MB |   rounds_to_conv |   seconds |   n_seeds |
|:----------|:-------------------|:----------|:------------|:-----------------------|:----------------|:--------------------------|-------------:|---------:|----------:|-------:|---------:|----------------:|-----------------:|----------:|----------:|
| London    | synthetic_injected | Federated | IID         | FedProx                | TCNAE           |                           |       0.5215 |   0.449  |    0.7259 | 0.4592 |   0.49   |         43.7279 |          17.6667 |   30.9214 |         3 |
| SGCC      | real_customer      | Federated | IID         | FederatedRFEnsemble    | RandomForest    | FedRF_ensemble_calibrated |       0.2917 |   0.3066 |    0.7681 | 0.3429 |   0.3392 |          2.9176 |           1      |  nan      |         3 |
| SGCC      | synthetic_injected | Federated | IID         | FedAvg                 | DenseAE         |                           |       0.4312 |   0.4307 |    0.7511 | 0.5554 |   0.5587 |         23.7793 |          17      |   10.9476 |         3 |
| UCI       | synthetic_injected | Federated | IID         | FederatedScoreEnsemble | IsolationForest | FedISE_mean               |       0.4904 |   0.4933 |    0.7771 | 0.514  |   0.5153 |          1.8928 |           1      |  nan      |         3 |

## 4_best_NonIID
| dataset   | label_type         | setting   | partition   | algorithm              | model           | variant                   |   val_pr_auc |   pr_auc |   roc_auc |     f1 |   val_f1 |   comm_total_MB |   rounds_to_conv |   seconds |   n_seeds |
|:----------|:-------------------|:----------|:------------|:-----------------------|:----------------|:--------------------------|-------------:|---------:|----------:|-------:|---------:|----------------:|-----------------:|----------:|----------:|
| London    | synthetic_injected | Federated | NonIID      | FedProx                | TCNAE           |                           |       0.5228 |   0.452  |    0.7257 | 0.4557 |   0.4891 |         43.7279 |          17.6667 |   30.9684 |         3 |
| SGCC      | real_customer      | Federated | NonIID      | FederatedRFEnsemble    | RandomForest    | FedRF_ensemble_calibrated |       0.2469 |   0.2465 |    0.7169 | 0.2799 |   0.2961 |          2.8571 |           1      |  nan      |         3 |
| SGCC      | synthetic_injected | Federated | NonIID      | FedAvg                 | DenseAE         |                           |       0.4324 |   0.4326 |    0.7515 | 0.5536 |   0.558  |         23.7793 |          17      |   10.9691 |         3 |
| UCI       | synthetic_injected | Federated | NonIID      | FederatedScoreEnsemble | IsolationForest | FedISE_mean               |       0.49   |   0.4903 |    0.7751 | 0.5084 |   0.5114 |          2.0347 |           1      |  nan      |         3 |

## 5_best_FL_algorithm
| dataset   | label_type         | algorithm   |   val_pr_auc |
|:----------|:-------------------|:------------|-------------:|
| London    | synthetic_injected | FedAvg      |       0.4429 |
| SGCC      | synthetic_injected | FedAdam     |       0.3725 |
| SGCC      | real_customer      | SCAFFOLD    |       0.0952 |

## 6_best_PR_AUC
| dataset   | label_type         | setting     | partition   | algorithm   | model             | variant   |   val_pr_auc |   pr_auc |   roc_auc |     f1 |   val_f1 |   comm_total_MB |   rounds_to_conv |   seconds |   n_seeds |
|:----------|:-------------------|:------------|:------------|:------------|:------------------|:----------|-------------:|---------:|----------:|-------:|---------:|----------------:|-----------------:|----------:|----------:|
| London    | synthetic_injected | Centralized | Pooled      | Centralized | TCNAttention      |           |       0.523  |   0.4855 |    0.7203 | 0.4606 |   0.4975 |               0 |              nan |   32.9055 |         3 |
| London_d  | synthetic_injected | Centralized | Pooled      | Centralized | DenseAE           |           |       0.641  |   0.5631 |    0.7495 | 0.4998 |   0.5997 |               0 |              nan |    0.9393 |         3 |
| SGCC      | real_customer      | Centralized | Pooled      | Centralized | MambaClassifier   |           |       0.3449 |   0.3381 |    0.7628 | 0.3834 |   0.383  |               0 |              nan |  395.758  |         3 |
| SGCC      | synthetic_injected | Centralized | Pooled      | Centralized | GaussianLatentEBM |           |       0.4456 |   0.4442 |    0.7523 | 0.5462 |   0.5492 |               0 |              nan |   20.5511 |         3 |
| UCI       | synthetic_injected | Centralized | Pooled      | Centralized | LSTMAE            |           |       0.7474 |   0.7236 |    0.8656 | 0.694  |   0.6937 |               0 |              nan |   22.9629 |         3 |
| UCI_d     | synthetic_injected | Centralized | Pooled      | Centralized | DenseAE           |           |       0.6994 |   0.6899 |    0.8139 | 0.6282 |   0.6676 |               0 |              nan |    0.6607 |         3 |

## 7_best_F1(val)
| dataset   | label_type         | setting     | partition   | algorithm   | model             | variant   |   val_pr_auc |   pr_auc |   roc_auc |     f1 |   val_f1 |   comm_total_MB |   rounds_to_conv |   seconds |   n_seeds |
|:----------|:-------------------|:------------|:------------|:------------|:------------------|:----------|-------------:|---------:|----------:|-------:|---------:|----------------:|-----------------:|----------:|----------:|
| London    | synthetic_injected | Federated   | IID         | SCAFFOLD    | LSTMAE            |           |       0.487  |   0.3861 |    0.7299 | 0.4838 |   0.5474 |         84.9869 |           4.6667 |   19.9302 |         3 |
| London_d  | synthetic_injected | Centralized | Pooled      | Centralized | DenseAE           |           |       0.641  |   0.5631 |    0.7495 | 0.4998 |   0.5997 |          0      |         nan      |    0.9393 |         3 |
| SGCC      | real_customer      | Centralized | Pooled      | Centralized | MambaClassifier   |           |       0.3449 |   0.3381 |    0.7628 | 0.3834 |   0.383  |          0      |         nan      |  395.758  |         3 |
| SGCC      | synthetic_injected | Federated   | IID         | SCAFFOLD    | DenseAE           |           |       0.4312 |   0.4307 |    0.7511 | 0.5555 |   0.5587 |         47.5586 |          17      |   12.1467 |         3 |
| UCI       | synthetic_injected | Centralized | Pooled      | Centralized | GaussianLatentEBM |           |       0.7286 |   0.7007 |    0.8539 | 0.6928 |   0.7007 |          0      |         nan      |   17.2251 |         3 |
| UCI_d     | synthetic_injected | Centralized | Pooled      | Centralized | DenseAE           |           |       0.6994 |   0.6899 |    0.8139 | 0.6282 |   0.6676 |          0      |         nan      |    0.6607 |         3 |

## 8_most_communication_efficient(>=95%_of_best_val_PR-AUC)
| dataset   | label_type         | setting   | partition   | algorithm              | model           | variant                   |   val_pr_auc |   pr_auc |   roc_auc |     f1 |   val_f1 |   comm_total_MB |   rounds_to_conv |   seconds |   n_seeds |   best_val |
|:----------|:-------------------|:----------|:------------|:-----------------------|:----------------|:--------------------------|-------------:|---------:|----------:|-------:|---------:|----------------:|-----------------:|----------:|----------:|-----------:|
| UCI       | synthetic_injected | Federated | IID         | FederatedScoreEnsemble | IsolationForest | FedISE_mean               |       0.4904 |   0.4933 |    0.7771 | 0.514  |   0.5153 |          1.8928 |           1      |  nan      |         3 |     0.4904 |
| SGCC      | real_customer      | Federated | IID         | FederatedRFEnsemble    | RandomForest    | FedRF_ensemble_calibrated |       0.2917 |   0.3066 |    0.7681 | 0.3429 |   0.3392 |          2.9176 |           1      |  nan      |         3 |     0.2917 |
| SGCC      | synthetic_injected | Federated | IID         | FedProx                | DenseAE         |                           |       0.4311 |   0.4306 |    0.7511 | 0.5552 |   0.5586 |         23.7793 |          17      |   13.645  |         3 |     0.4324 |
| London    | synthetic_injected | Federated | NonIID      | FedProx                | TCNAttention    |                           |       0.5165 |   0.4469 |    0.7257 | 0.4576 |   0.4927 |         40.2855 |          17.3333 |   34.8458 |         3 |     0.5228 |

## 9_best_worst_client(descriptive,test)
| run_id                                       |   worst |   best |   mean |    gap |
|:---------------------------------------------|--------:|-------:|-------:|-------:|
| fed_London_NonIID_FedAdam_TCNAttention_s123  |  0.4413 | 0.49   | 0.466  | 0.0487 |
| fed_London_NonIID_SCAFFOLD_TCNAttention_s123 |  0.4346 | 0.5224 | 0.4777 | 0.0878 |
| fed_SGCC_IID_SCAFFOLD_DenseAE_s2026          |  0.4323 | 0.4496 | 0.4427 | 0.0173 |
| fed_SGCC_IID_FedAvg_DenseAE_s2026            |  0.4323 | 0.4498 | 0.4429 | 0.0175 |
| fed_SGCC_IID_FedProx_DenseAE_s2026           |  0.4321 | 0.4493 | 0.4424 | 0.0172 |
| fed_London_NonIID_FedAvg_TCNAttention_s123   |  0.4293 | 0.5219 | 0.4759 | 0.0926 |

## 10_best_cross_dataset(descriptive)
| resolution   | label_type         | model           |   pr_auc |
|:-------------|:-------------------|:----------------|---------:|
| daily        | synthetic_injected | DenseAE         |   0.486  |
| halfhour     | synthetic_injected | IsolationForest |   0.475  |
| halfhour     | synthetic_injected | DenseAE         |   0.4634 |
| daily        | synthetic_injected | IsolationForest |   0.4483 |
| halfhour     | synthetic_injected | TCNAE           |   0.4142 |
| halfhour     | synthetic_injected | MambaAE         |   0.4138 |