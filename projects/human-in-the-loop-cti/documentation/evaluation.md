# 🧪 Testing and Evaluation

## 📌 1. Overview

The AI pipeline was evaluated to measure how accurately it extracts Cyber Threat Intelligence (CTI) entities and relationships from documents.

The evaluation focused on extraction accuracy, the effectiveness of the AI pipeline and the reliability of its outputs.

## 📚 2. Evaluation Dataset

A gold-standard dataset was prepared by the project team to compare the pipeline outputs against manually checked CTI claims.

The dataset contained:

- **34 CTI reports**
- **338 manually checked claims**
- **Development set:** 19 reports containing 171 claims, used for improvements and comparisons.
- **Test set:** 15 reports containing 167 claims, reserved for the final evaluation.

The test set was kept separate during development to assess performance on reports the pipeline had not previously used for improvements.

The evaluation scripts and testbed are available here: [**View Evaluation Testbed**](PASTE_GITHUB_EVALUATION_LINK_HERE).

## 📊 3. Evaluation Metrics

The pipeline was evaluated using three main metrics:

| Metric | Purpose |
|---|---|
| **Precision** | Measures how many extracted claims were correct. |
| **Recall** | Measures how many claims from the gold-standard dataset were successfully identified. |
| **F1 Score** | Combines precision and recall to provide an overall measure of extraction performance. |

Claims were compared using strict matching, which required the source entity, relationship type, target entity and relationship direction to match.

## 📈 4. Key Evaluation Results

The improved pipeline was compared against the original pipeline using 15 previously unseen CTI reports.

| Metric | Original Pipeline | Improved Pipeline |
|---|---:|---:|
| Precision | 0.68 | 0.55 |
| Recall | 0.16 | 0.35 |
| Strict F1 Score | 0.26 | 0.43 |
| Correct Claims | 53 | 116 |
| Errors | 134 | 86 |

The results showed that:

- The number of correctly identified claims increased from 53 to 116.
- Recall more than doubled, increasing from 0.16 to 0.35.
- The strict F1 score improved from 0.26 to 0.43.
- The number of errors decreased from 134 to 86.
- Precision decreased from 0.68 to 0.55, meaning the improved pipeline identified more claims but also produced more incorrect claims.

Overall, the improved pipeline identified substantially more correct CTI relationships, although further improvements are needed to reduce unsupported claims.

## ⚙️ 5. Model and Pipeline Evaluation

Different model configurations and AI agent designs were compared during development.

The evaluation supported the following decisions:

- **Model selection:** Nemotron 3 Super 120B achieved better extraction performance than the smaller Nemotron 3.5 Lightning 30B in the tested configurations.

These comparisons supported the selection of the judge-based sequential pipeline.

## ⚠️ 7. Limitations

The evaluation identified several limitations:

- **Dataset coverage:** Most reports in the gold-standard dataset were government cybersecurity advisories. Performance on vendor blogs and news articles has not been established.
- **Manual annotations:** The gold-standard dataset was prepared and checked by the project team rather than independent external experts.
- **Cross-chunk relationships:** The pipeline processes one chunk at a time and does not currently identify relationships where the relevant entities appear in different chunks.
- **Model version:** The evaluation was conducted using Nemotron 3 Super 120B. The delivered system uses its successor, Nemotron 3.5 Super VL 120B, which has not yet been evaluated.
- **Human review:** The evaluation measured AI extraction performance, not reviewer acceptance rates or the time required for human review.

## 🎯 8. Conclusion

The evaluation demonstrated improvements in the pipeline's ability to identify CTI claims from previously unseen reports. The improved pipeline achieved a higher recall and F1 score, although precision decreased.

The results support the use of a sequential AI pipeline with a judge stage, while highlighting the importance of human review to verify extracted intelligence.

Further improvements should focus on reducing unsupported claims, expanding dataset coverage and supporting relationships across different text chunks.
