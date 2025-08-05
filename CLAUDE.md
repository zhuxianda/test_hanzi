# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains Chinese character decomposition data in a single text file (`汉字拆解结果.txt`). The file contains structured data showing how Chinese characters (汉字) can be broken down into their constituent components or radicals.

## Data Format

The main data file follows this format:
- Each line contains: `序号→字符 [组件1, 组件2, ...]` 
- Characters that cannot be decomposed are marked as `[无法拆解]`
- Components are separated by commas and enclosed in square brackets
- The file contains thousands of entries covering a comprehensive set of Chinese characters

## Working with the Data

When working with this repository:
- The text file uses UTF-8 encoding for proper Chinese character display
- Line numbers correspond to character sequence numbers in the decomposition system
- Some characters have complex multi-level decompositions with multiple components
- The decomposition follows traditional Chinese character structure analysis

## File Structure

- `汉字拆解结果.txt` - Main data file containing character decompositions
- `.vscode/` - VS Code configuration (untracked)