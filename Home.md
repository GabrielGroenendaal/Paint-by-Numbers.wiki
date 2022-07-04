# Paint-by-Numbers

## Background and Overview
Picross is a form of [Nonogram (https://en.wikipedia.org/wiki/Nonogram), picture logic puzzles in which cells on a grid must be colored or left blank according to numbers at the side of the grid to reveal a hidden pixel art-like picture. 

We want to create a website where users will be able to create, share, and solve Picross puzzles. Users will be able to generate Picross puzzles for pictures of their choice, either by uploading images or creating them using in-site drawing tools. These images will be bundled with the Puzzle created, and eventually revealed to any user that successfully solves the puzzle. 

Users will have the option to make an account which will allow them to store libraries of puzzles they've created and of puzzles they're attempting to solve, storing their progress between sessions and between devices. 



***

## Functionality and MVPs
* User Accounts 
  * Frontend User Auth
  * Library
     * Authored Puzzles
     * Saved Puzzles
* Puzzles 
  * Solve Puzzles
  * Share Puzzle 
  * Access Puzzle
* Puzzle Generator
  * Generate Random Puzzle 
  * Select Random Puzzle from Library  
* Puzzle Creation Tools
  * Convert Image to Puzzle
  * Draw Puzzle
  * Edit Puzzle 

***

## Technologies and Technical Challenges
We plan to build the app using React, Node.js, MongoDB, Express, as a complete MERN project. 

In addition, we want to utilize **pixelation APIs** to take images either uploaded to the app or created within the app with our drawing interface and convert them into pixelated versions that we can split into a 2d array of colors. 

We will want to store the original image using cloud storage of some kind, such as **AWS**. 

We may utilize libraries in order to create juicy, satisfying animations for the flipping of tiles and generation of puzzles.

***

## Group Members and Work Breakdown 
### Gabriel
* **Role**: Team Lead & Flex Engineer
* **Responsibilities**: 
   * Front-end React Components (User Interactions: Solving/Editing/Creating Puzzles)
   * Broad conceptual design
   * Back-end Database Construction
   * Core Game Logic

### Karen Polanco
* **Role**: Front-end Engineer
* **Responsibilities**: 
   * Front-end React Component
   * CSS Styling 
   * Creating art assets
   * Compiling image libraries for themes / genres
    
### Michael Ramoutar
* **Role**: Back-end Engineer & Flex Engineer
* **Responsibilities**: 
   * Back-end Database Management 
   * Logic for storing, pixelating, and processing Images
   * Puzzle Creation Tools