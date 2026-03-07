The MVP (Minimum Viable Product) represents the smallest version of Funfanti that still demonstrates the core value of the application. The goal of the MVP is to validate the main concept of the product: delivering short, engaging quiz interactions that can be completed in around a short period of time during everyday phone usage.

To determine which features should be included in the first release, all candidate features were evaluated using an **Impact - Effort Matrix**. This method helps our development team prioritize features based on two criteria:

- **Impact**: the level of value the feature provides to users.
- **Effort**: the estimated development complexity and time required to implement the feature.

Features with **high impact and low or moderate effort** are prioritized for the MVP — _must-have features_, while features with lower impact or higher implementation complexity are postponed to later versions and can be considered as _should-have_ or _could-have features_.

---


# Impact–Effort Matrix

<img src="https://github.com/user-attachments/assets/3f282248-4f7d-4231-878f-5988eeb9f641" width="700" height="600">



| Feature                             | Impact | Effort | Priority | Included in MVP |
| ----------------------------------- | ------ | ------ | -------- | --------------- |
| Quick question pop-up               | High   | High   | P1       | Yes             |
| Answer quiz question                | High   | Low    | P1       | Yes             |
| Question timer                      | High   | Low    | P1       | Yes             |
| Show answer & explanation           | High   | Low    | P1       | Yes             |
| Built-in question sets              | High   | Medium | P1       | Yes             |
| Topic Selection                     | High   | Low    | P1       | Yes             |
| Basic customization                 | Medium | Medium | P2       | No              |
| Create personal question sets       | Medium | High   | P3       | No              |
| Question sharing                    | Medium | High   | P3       | No              |
| Account / login system              | Low    | High   | P3       | No              |
| Leaderboard / advanced gamification | Low    | Medium | P3       | No              |

---

# Selected MVP Features

Based on the Impact–Effort analysis, the following features were selected for the first version of **Funfanti**.

## 1. Quick Question Pop-up

This feature allows the application to display a short quiz question when the user interacts with their phone or at configured moments. This mechanism represents the core identity of Funfanti, as it transforms short moments of phone usage into quick learning opportunities.

Without this feature, the application would function like a typical quiz app and lose its unique concept.

## [[2. Answer Quiz Question|User Flows#answer-questions]]

Users can answer multiple-choice questions directly within the quick interaction interface. This is the main user action in the application.

The interaction must be simple and fast so that the entire process can be completed within a few seconds.

## 3. Question Timer

A short countdown timer limits the time available to answer each question. The timer encourages quick thinking, keeps interactions short, and introduces a light game-like tension that makes the experience more engaging.

## 4. Show Answer & Explanation

After the user selects an answer, the system immediately shows whether the answer is correct or incorrect, then displays an explanation.

Instant feedback ensures that even short interactions feel complete and satisfying for the user.

## 5. Built-in Question Sets

The application includes a number of pre-made quiz sets organized by topic. This ensures that users can start using the application immediately after installation without needing to create their own content.

## [[6. Topic Selection|User Flows#select-topics]]

This feature allows users to browse and select specific categories or subjects they are interested in from the available question library.

By tailoring the content to the user’s preferences (e.g., **General Knowledge, English, or Fun Facts**), this feature ensures that every quick interaction is relevant and provides immediate value.

It gives users control over what they learn, making the app feel more personalized and enhancing long-term engagement.

---

# Features Planned for Later Versions

Some features were intentionally excluded from the MVP because they require significantly more development effort or are not essential for demonstrating the core value of the product.

These features include:

- Creating personal question sets
- Basic customization
- Sharing question sets with other users
- Account and login system
- Leaderboards and advanced gamification features
