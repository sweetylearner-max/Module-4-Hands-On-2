# Real-Time Chat Application

A basic Android real-time chat app using **Firebase Authentication** and **Firebase Realtime Database** for live messaging between users.

---

## Output Screenshots

<p align="center">
  <img src="https://github.com/user-attachments/assets/36b696a8-30ef-40d3-b3ff-21b9897599e0" width="22%"/>
  <img src="https://github.com/user-attachments/assets/a66e0608-a887-48ec-912f-ab98223797ae" width="22%"/>
  <img src="https://github.com/user-attachments/assets/169321f7-0d91-4b5e-a69f-aa912cdd68c3" width="22%"/>
  <img src="https://github.com/user-attachments/assets/4dc54d09-69de-49a5-8093-4291d2502394" width="22%"/>
</p>
   
---

## Features

- **Firebase Auth** — email/password login and sign-up
- **Firebase Realtime Database** — messages sync in real-time across devices
- **Chat bubbles** — sent messages (purple, right-aligned), received (dark grey, left-aligned)
- **Sender name** shown in teal above each received message
- **Set Name** button to customize display name
- Dark theme UI (`#121212` background)
- Messages sorted by timestamp, auto-scrolls to latest

---

## Project Structure

```
src/main/java/project/project2/
├── LoginActivity.kt     ← Firebase Auth login/signup toggle
├── MainActivity.kt      ← Chat screen, Realtime DB listener
└── ChatAdapter.kt       ← RecyclerView with sent/received view types

res/layout/
├── activity_login.xml       ← Dark login screen
├── activity_main.xml        ← Toolbar + RecyclerView + input bar
├── item_message_sent.xml    ← Purple right-aligned bubble
├── item_message_received.xml← Grey left-aligned bubble with sender
└── dialog_set_name.xml      ← Name change dialog
```

---

## How Real-Time Messaging Works

```kotlin
// Listen for new messages
FirebaseDatabase.getInstance()
    .getReference("messages")
    .addValueEventListener(object : ValueEventListener {
        override fun onDataChange(snapshot: DataSnapshot) {
            // Update RecyclerView with new messages
        }
    })

// Send a message
messagesRef.push().setValue(message)
```

---

## Requirements

- Android Studio Hedgehog or later
- Min SDK: 24
- Language: Kotlin
- Services: Firebase Authentication, Firebase Realtime Database
- Theme: Dark (`#121212`) + Material Components Purple (`#6200EE`)
