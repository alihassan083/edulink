# EduLink — Project Overview

EduLink is an online education platform. It was built as a final year project in 2025–2026 for the BS Information Technology program at The Islamia University of Bahawalpur, Rahim Yar Khan Campus.

## The Problem

Students and teachers often share course material in different places, such as messages, emails, and printed notes. This makes it hard to find the right material at the right time, and hard to keep track of who can see what.

## The Solution

EduLink brings courses and learning content together in one web application. Users sign in with Firebase Authentication. Teachers can manage courses and content, and students can view the material they need. The interface is built with React so it is clear and works well on different screen sizes.

## Main Modules

- **Authentication** — sign-up, sign-in, and sign-out with Firebase Authentication
- **User Roles** — student and teacher roles with different access
- **Course Management** — create and organize courses
- **Content Management** — add and view learning material inside courses
- **Data Storage** — course and user data stored in Firebase Firestore

## How the System Works

1. A user opens EduLink and signs in.
2. Firebase Authentication checks the user and their role.
3. A teacher can create courses and add content.
4. A student can open courses and view the content.
5. All data is saved in Firebase Firestore, so it stays available when the user comes back.

This is a simple overview of the project. The main project description is in the [README](../README.md).
