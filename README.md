
# Learn computer science basics  gaming

## 1. Introduction

This project was developed following a **user-centered design process**, with the primary goal of creating an educational system that enhances the learning experience of young students in the field of computer science through **interactive and engaging technologies**.  
The focus was on students aged **18 to 25**, enrolled in both **formal (e.g., university, high school)** and **informal (e.g., online)** computer science courses. The study aimed to identify their needs and challenges to design a solution that supports effective and enjoyable learning.



## 2. User Research

### 2.1 Needfinding
The research phase involved interviews and observations of potential users — both **beginner learners** and **advanced students**. The objective was to understand how they interact with study materials, teachers, and digital tools, and how they perceive learning in computer science.

### 2.2 Identified User Needs
Based on user interviews and analysis, three primary **deep user needs** were identified:

1. **Apply computer science concepts in a practical way**  
   Many students struggle to understand abstract technical ideas without real-world examples or visual aids.

2. **Access comprehensive self-study materials**  
   Users require structured and detailed resources that allow for independent learning and review.

3. **Maintain attention during frontal lessons**  
   Traditional lectures often fail to sustain engagement, especially for abstract subjects.



## 3. Proposed Solution

The proposed solution aims to:
> **Help students visualize and interact with abstract computer science concepts using practical and visual examples, while increasing engagement through gamification.**

By combining visualization (animations, AR) with interactive learning, the project supports the understanding of challenging topics and keeps learners motivated.



## 4. Task Definition

Three levels of user tasks were defined to align with the user needs:

| Task Type | Description |
|-|-|
| **Simple** | Learn a new computer science topic |
| **Moderate** | Track progress across completed topics |
| **Complex** | Provide feedback about unclear or difficult topics |

These tasks were selected to tackle issues related to engagement, self-assessment, and iterative improvement of learning content.

### Story board

![alt text](image-2.png)


## 5. Prototyping Process

### 5.1 Low-Fidelity Prototypes
Low-fidelity **paper prototypes** were developed to quickly explore and test interaction ideas without full implementation.  
Two modalities were considered:
- **Augmented Reality for Tablets (Android/iPadOS)**
- **Mobile Application (Android/iOS)**

These prototypes enabled rapid and low-cost iteration over user interface layouts and task flows.

#### AR prototype
![alt text](image.png)

#### Mobile application prototype
![alt text](image-1.png)

### 5.2 Heuristic Evaluations

#### AR for Tablet
- **Strengths:** Good intuitiveness, minimalism, and linear navigation.  
- **Weaknesses:** Inconsistent button styles, lack of feedback in quizzes, and overcrowded homepage.  
- **Recommendations:**  
  - Standardize navigation and button styles  
  - Provide feedback during quizzes  
  - Split the homepage into separate sections for better clarity

#### Mobile Version
- **Strengths:** Easy navigation, engaging concept (broken PC fixing itself as user learns), and thematic coherence.  
- **Weaknesses:** Limited user control when answering questions, redundant helper character, unclear differentiation between theory and quiz screens.  
- **Recommendations:**  
  - Improve user freedom  
  - Reduce redundancy in helper dialogues  
  - Add feedback for incorrect answers



## 6. Violation Resolution and High-Fidelity Prototype

Based on the heuristic evaluations, a **Violation Resolution Plan** was developed.  
The **AR Tablet prototype** was selected as the main direction, integrating effective features from the mobile version.

Key improvements included:
- Consistent navigation with a bottom bar for smoother transitions
- Enhanced feedback and guidance mechanisms
- Integration of the feedback form from the mobile prototype
- Improved visual hierarchy and layout

This final **High-Fidelity Prototype** merges the strengths of both versions, focusing on clarity, usability, and engagement.

![alt text](image-3.png)

## 7. Implementation

### 7.1 Development Environment
The application was developed in **Unity**, leveraging:
- **AR Foundation** for augmented reality interactions  
- **UI Toolkit** for building the user interface  
- **C# scripts** for application logic  
- **Blender** for the creation of 3D models

Unity was chosen for its robust cross-platform capabilities and support for immersive learning experiences.

### 7.2 Prototype Details

#### Chapter Selection Page
The entry point for users, allowing them to browse available chapters, view progress, and choose where to begin.

#### Topic Selection Page
Users select topics within chapters. Topics unlock sequentially once users pass quizzes with at least 60% accuracy.

#### AR Explanation Page
Displays **3D models** and **step-by-step explanations** of topics. Users can skip explanations or submit feedback via a form.

#### Quiz Page
Allows users to test knowledge through quizzes. After completion, a summary with correct answers and errors is shown.

#### Profile Page
Shows user statistics: completion percentages, leaderboard rank, and progress summary. Users can also log out from this page.



### Data Management

- All chapter, topic, and quiz data are stored in **read-only JSON files** embedded within the app.  
- Application state (progress, achievements) is saved locally using **Unity’s persistent storage**.  
- **No login system** is currently implemented; a mock account is used.  
- **Leaderboard** and **feedback** functionalities are partially mocked for demonstration purposes.  
- The application currently includes **three AR scenes**, each hand-crafted and animated.


### Demo

![alt text](photo_2025-10-15_17-39-55.jpg) 
![alt text](photo_2025-10-15_17-39-59.jpg) 
![alt text](photo_2025-10-15_17-39-58.jpg)


## 9. Usability Testing

Usability tests were conducted with **beginner**, **intermediate**, and **advanced** users to evaluate task completion, interaction smoothness, and overall satisfaction.

### 9.1 Results Summary
- **Overall task success rate:** 86.22%  
- **Most successful tasks:** Completing topics and checking chapter progress  
- **Challenging tasks:** Providing feedback, consulting statistics, and completing missions

The AR feature received particularly positive feedback for being **engaging and effective**, despite minor technical issues.  
Areas for improvement include:
- Better visual recognition of mission and feedback buttons  
- Clearer statistical visualization  
- Enhanced feedback mechanisms



## 10. Conclusion

The project successfully demonstrates the potential of **Augmented Reality** and **gamification** in supporting computer science education.  
Through iterative design, user feedback, and usability evaluations, the application evolved into a **functional and interactive prototype** that helps learners visualize abstract concepts and remain motivated throughout the learning process.

Future work includes:
- Expanding AR scenes to cover more topics  
- Implementing a dynamic backend for content management  
- Adding real authentication and cloud-based data synchronization

