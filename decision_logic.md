# Decision Logic

## Hard Rules
- Security alert → NOW
- Expired notification → NEVER

## Fatigue Score
fatigue_score =
notifications_last_hour +
channel_frequency +
similarity_count

## AI Model Output
P(NOW), P(LATER), P(NEVER)

Final Decision = argmax(probabilities)

## Explainability
Each decision logs:
- Decision
- Reason
- Timestamp
