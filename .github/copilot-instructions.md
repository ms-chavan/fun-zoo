# Copilot Instructions for FunZoo – Learn & Play for Kids

## Project Overview
This is a React Native Android app for toddlers and young kids.
Focus: fun learning with animals, alphabets, sounds, and simple games.

## Tech Stack
- React Native CLI (not Expo)
- JavaScript (no TypeScript for now)
- No Redux (use useState / Context if needed)
- React Navigation for routing

## UI Guidelines
- Large touch targets (minimum 80px height)
- Bright, playful colors (yellow, blue, green)
- Rounded buttons (borderRadius 20+)
- Cartoon-style UI
- Minimal text, more visuals
- Avoid complex layouts

## UX Behavior
- Every tap should give feedback:
  - Sound (animal sounds, clicks)
  - Animation (scale, bounce, fade)
- Keep interactions simple and intuitive

## Project Structure
src/
  components/
  screens/
  navigation/
  assets/
    images/
    sounds/
  utils/

## Coding Rules
- Use functional components only
- Use hooks (useState, useEffect)
- Keep components small and reusable
- Use StyleSheet (avoid inline styles unless necessary)
- Avoid heavy UI libraries

## Features to Support
- Animal learning screen (image + sound)
- Alphabet learning screen
- Fun mini games (tap sequence, memory)
- Simple navigation between screens

## Performance
- Optimize for low-end Android devices
- Avoid heavy dependencies
- Keep animations lightweight

## Android Build
- Must support debug APK and signed release APK
- Ensure compatibility with Android Studio and Gradle builds

## Code Style
- Clean and readable
- Use meaningful component names
- Add comments where helpful

## Goal
Make the app fun, fast, and easy for toddlers to use.
