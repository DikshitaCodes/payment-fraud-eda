# <span style="color: steelblue;">Business Insight Report</span>

### <span style="color: lightblue;">*Key Findings*</span>

##### 1. Fraud is rare but structurally dangerous
Only 0.17% of transactions are fraudulent, 492 out of 284,807. Despite low volume, the class imbalance makes automated detection extremely difficult. Standard models would predict "legitimate" every time and still be 
99.83% accurate, yet miss every fraud case.


##### 2. Fraudsters operate around the clock
The dataset spans 48 hours of European card transactions across 2 days. Legitimate transactions follow a clear human pattern, peaking during business hours on both days and dropping sharply at night around the 
24-hour mark. Fraud transactions show no such pattern, remaining flat and consistent across all hours including late night and early morning. This suggests fraudulent activity is either automated, bot-driven, or 
originates from different time zones, unlike genuine cardholders who shop during waking hours.

##### 3. Card testing behaviour confirmed
Fraud median transaction amount is €9.25 versus €22.00 for legitimate purchases yet fraud average is €122 versus €88 for legitimate. This wide gap between fraud median and average reveals a two-stage pattern: fraudsters first test stolen cards with micro-transactions to confirm the card is active, then follow up with significantly larger withdrawals once the card is verified as working.

##### 4. High-value fraud is the real financial exposure
Statistical outlier analysis using the IQR method identified 69 fraud transactions exceeding the upper threshold of €263, averaging €625.55 each. These represent the successful post-testing hits, the point at which a fraudster has confirmed a card works and moves in for the large withdrawal. The €500+ amount bucket carries the highest fraud rate of any segment at 0.383%, nearly double the overall fraud rate.

##### 5. Transaction amount alone is a poor fraud predictor
Fraud rate follows a U-shape across amount buckets highest at €0-10 (0.226%) and €500+ (0.383%), lowest in the €10-50 middle range (0.063%). This non-linear pattern means simple amount thresholds cannot reliably flag fraud. However, behavioural features V14 (-0.30), V17 (-0.33) and V10 (-0.22) show the strongest negative correlation with fraud when these values are high, fraud is significantly less likely.



### <span style="color: lightblue;">*Recommendations*</span>

##### 1. Introduce micro-transaction monitoring
Flag all transactions under €10 from cards with no prior transaction history for enhanced authentication. This directly targets the card testing entry point the first stage of the fraud lifecycle identified in this analysis.

##### 2. Apply step-up authentication for high-value transactions
Transactions above €263, particularly from cards that recently made a micro-transaction should trigger mandatory step-up authentication such as 3DS. The €500+ bucket carries the highest fraud rate and represents the greatest financial exposure per incident.

##### 3. Build a behavioural scoring model using V14, V17 and V10
Amount and time are weak fraud signals. Features V14, V17 and V10 show the strongest correlation with fraudulent activity and should form the foundation of a real-time transaction risk scoring model. Combined with time of day patterns, these features could significantly improve fraud detection rates without increasing false positive rates for legitimate customers.
 
