# PROJECTS Supervised Machine Learning
## Conversion rate challenge
Model : LogisticRegression

              precision    recall  f1-score   support

           0       0.99      1.00      0.99     55080
           1       0.87      0.69      0.77      1836

    accuracy                           0.99     56916
    macro avg       0.93      0.84     0.88     56916
    weighted avg    0.99      0.99     0.99     56916
    
   
   [[54883   197]
    [  570  1266]]
    
ROC AUC: 0.9868832302549035

Model : GradientBoostingClassifier
            
            precision    recall  f1-score   support

           0       0.99      1.00      0.99     55080
           1       0.86      0.69      0.77      1836

    accuracy                            0.99     56916
    macro avg       0.93      0.84      0.88     56916
    weighted avg    0.99      0.99      0.99     56916

[[54878   202]
 [  573  1263]]
 
ROC AUC: 0.9863066525932571

Model : Tuned LogisticRegression
              
              precision    recall  f1-score   support

           0       0.99      0.99      0.99     55080
           1       0.81      0.74      0.77      1836

    accuracy                            0.99     56916
    macro avg       0.90      0.87      0.88     56916
    weighted avg    0.99      0.99      0.99     56916

[[54768   312]
 [  480  1356]]
 
ROC AUC: 0.9868945032220908



