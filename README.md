# Tutorial Hell Escape Pod

A blockchain-based intervention system designed to help developers break free from the endless cycle of tutorial consumption and actually start building.

## Overview

Tutorial Hell Escape Pod is a smart contract system that tracks and gamifies the process of escaping "tutorial hell" - the phenomenon where developers endlessly consume educational content without applying their knowledge through real projects.

## The Problem

Many developers fall into these patterns:
- **Bookmarking Syndrome**: Saving hundreds of "I'll read this later" articles that never get read
- **Tutorial Recursion**: Building the same beginner projects repeatedly across different frameworks
- **Course Collection Hoarding**: Accumulating courses without completing them or applying the knowledge

## The Solution

This system provides two core smart contracts that work together to detect and intervene in tutorial hell behaviors:

### 1. Bookmark Folder of Shame Calculator
Tracks and counts saved articles, tutorials, and resources that remain unread over time. It calculates a "shame score" based on the age and quantity of bookmarked but unread content, particularly focusing on items from years past that will likely never be revisited.

### 2. Todo App Tutorial Recursion Breaker
Monitors how many times a developer has built the same "beginner" projects (todo apps, calculators, weather apps, etc.) across different frameworks or languages. When a threshold is reached, it triggers an intervention to encourage moving on to more challenging projects.

## Features

- **Transparent Tracking**: All data is stored on-chain for accountability
- **Milestone Detection**: Automatically identifies when patterns indicate tutorial hell
- **Intervention Triggers**: Smart alerts when it's time to stop learning and start building
- **Progress Incentives**: Rewards developers who break free from the cycle
- **Community Accountability**: Public metrics (optional) for peer support

## Smart Contract Architecture

The system consists of two independent smart contracts:

1. **bookmark-folder-of-shame-calculator**: Manages bookmark tracking, age calculation, and shame scoring
2. **todo-app-tutorial-recursion-breaker**: Tracks project repetition, detects patterns, and triggers interventions

Each contract operates independently without cross-contract calls, ensuring simplicity and reliability.

## Use Cases

- **Self-Accountability**: Track your own tutorial consumption and building habits
- **Learning Communities**: Create collective challenges to escape tutorial hell together
- **Bootcamp Incentives**: Educational programs can use this to ensure students practice building
- **Developer Coaching**: Mentors can help mentees track progress objectively

## Technology Stack

- **Blockchain**: Stacks blockchain
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js and npm (for testing)
- Stacks wallet for deployment

### Installation

```bash
# Clone the repository
git clone https://github.com/balamuhammad7908-art/Tutorial-Hell-Escape-Pod.git
cd Tutorial-Hell-Escape-Pod

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
npm test
```

## Contract Deployment

Deploy to Stacks testnet:

```bash
clarinet deploy --testnet
```

Deploy to mainnet:

```bash
clarinet deploy --mainnet
```

## Contributing

Contributions are welcome! Whether it's improving the intervention algorithms, adding new tracking metrics, or enhancing the user experience, feel free to open issues and pull requests.

## License

MIT License - see LICENSE file for details

## Acknowledgments

Built with empathy for developers everywhere who've watched one too many "Build a Full Stack App" videos.

Remember: **The best way to learn is to build something real, not to watch someone else build it.**
