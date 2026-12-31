# SaveSimple – AI-Powered Budgeting Workflow

An AI-powered personal budgeting application designed to help users create personalized budgets based on their income, expenses, financial goals, and individual spending priorities.

**Project Type:** Cal Poly Pomona Senior Class Project

**My Focus:** AI Agent Integration, Data Processing, and Application Development  
**Repository:** [SaveSimple – Original Project](https://github.com/kennethphammm/SaveSimple)

---

## 1. Project Overview

SaveSimple is a personal budgeting application that uses an AI-powered workflow to help users develop budgets tailored to their financial circumstances and spending preferences.

Rather than generating generic budgeting recommendations, the application incorporates user-specific financial information and questionnaire responses to produce personalized spending allocations.

My contribution focused on connecting user information stored in Firebase with the AI budgeting workflow and ensuring that questionnaire responses were correctly interpreted before being processed by the AI model.

## 2. Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Application logic and functionality |
| Firebase Authentication | User authentication |
| Cloud Firestore | User profile and financial data storage |
| OpenRouter | AI model API integration |
| AI Agent | Personalized budget generation |

*Note: Confirm the specific AI model name and version before publishing.*

## 3. AI Workflow Architecture

The budgeting workflow connects multiple application components to transform user-provided information into personalized budget recommendations.

**Workflow:**

1. **User Authentication:** Firebase Authentication identifies the current user.
2. **Financial Data Retrieval:** The application retrieves the authenticated user's profile from Cloud Firestore.
3. **Questionnaire Processing:** User responses about financial goals and the importance of different spending categories are collected and stored.
4. **Data Mapping and Context Preparation:** Questionnaire responses are mapped to their corresponding spending categories and combined with the user's financial information.
5. **AI Processing:** The AI agent receives the user's financial context and category preferences to generate personalized budget allocations.
6. **Budget Output:** The application presents the recommended budget to the user.

## 4. Data Retrieval and Integration

An important part of the workflow was retrieving the correct user information before passing it into the budgeting process.

The application used Firebase Authentication to identify the current user and Cloud Firestore to retrieve their corresponding financial profile.

Example from the application:

```dart
Future<UserModel?> getCurrentUserModel() async {
  final user = _auth.currentUser;
  if (user == null) return null;

  final doc = await _firestore
      .collection('users')
      .doc(user.uid)
      .get();

  if (!doc.exists) return null;

  return UserModel.fromMap(doc.data()!, doc.id);
}
```

This function retrieves the authenticated user's document and converts the stored information into a structured `UserModel` object.

The retrieved information serves as part of the context used in the AI budgeting workflow.

## 5. AI Agent: Personalized Budget Generation

The AI agent uses multiple pieces of user-specific information to produce budget recommendations.

**Inputs include:**
- User income
- Existing expenses
- Financial goals
- Questionnaire responses
- Spending category preferences

**Expected output:**
- Personalized spending allocations
- Recommended category budgets
- Budget recommendations aligned with the user's financial priorities

The purpose of the AI workflow is to produce recommendations that are both financially feasible and relevant to the individual user.

## 6. Testing and Output Validation

A major part of developing the AI workflow was ensuring that the information passed between the application, database, and AI model was accurate.

I focused on several validation areas:

**Questionnaire-to-Database Accuracy**
- Tested whether questionnaire responses were correctly transferred and stored in Firestore.
- Checked that answers were mapped to their corresponding spending categories.

**AI Input Accuracy**
- Verified that the AI model was interpreting the correct questionnaire answers for each spending category.
- Checked that user preferences were accurately represented in the information supplied to the AI agent.

**Financial Feasibility**
- Tested generated budgets to ensure total allocations did not exceed the user's available income.
- Evaluated whether recommended category allocations aligned with the user's stated priorities.

These checks helped identify potential data-mapping issues before they could affect the resulting budget recommendations.

## 7. Challenges and Lessons Learned

One challenge was maintaining consistency across multiple stages of the workflow.

Even when the AI model received information successfully, incorrectly mapped questionnaire responses could result in recommendations that did not reflect the user's actual preferences.

This highlighted the importance of validating data before it reaches an AI model.

Through testing the questionnaire, Firestore data, and AI input, I gained experience understanding how upstream data quality directly affects downstream AI outputs.

## 8. Key Takeaways

Through SaveSimple, I gained hands-on experience with:

- Integrating AI capabilities into a mobile application.
- Building multi-step workflows that connect user data, databases, and AI models.
- Retrieving and structuring user information with Firebase and Firestore.
- Connecting questionnaire responses to AI model inputs.
- Testing AI outputs against financial constraints and user preferences.
- Identifying and troubleshooting data-mapping issues.

**The biggest takeaway:** Building a useful AI application requires more than connecting an API to a model. The quality of the output depends on the accuracy of the data, the design of the workflow, and the validation performed at each stage.

---

*SaveSimple was developed collaboratively as a university senior project. This document describes my contributions to the AI budgeting workflow and associated data integration and validation processes.*
