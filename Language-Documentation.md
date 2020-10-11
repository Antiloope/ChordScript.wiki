# Welcome to ChordScript language documentation

## <a name="intro">Intro</a>

This documentation is a detailed description of the main syntax and characteristics of the language with examples on each section. It's designed for developers and it can be a bit tedious. If you are new with ChordScript, you should start with the [tutorial]() and go back here if you have a specific query.


## Index

1. **[Intro](#intro)**

2. **[Language basics](#language-basics)**

    - [What CS do?](#what-cs-do?)

    - [Demo examples](#demo-examples)

3. **[Data types and methods](#data-types-and-methods)**

    - [Basic types](#basic-types)

    - [Playables](#playables)

    - [Examples](#types-examples)

4. **[Flow control](#flow-control)**

    - [FOR statement](#for-statement)

        - [Examples](#for-examples)

    - [IF statement](#if-statement)

        - [Examples](#if-examples)

5. **[Functions](#functions)**

    - [Definition](#definition)

    - [Examples](#function-examples)

6. **[Synthesis](#synthesis)**

    - [Concepts](#concepts)

    - [Operations](#operations)

    - [Examples](#synthesis-examples)

## Language basics

### What CS do?

*ChordScript* is a [dynamic](https://en.wikipedia.org/wiki/Dynamic_programming_language), [strongly typed](https://en.wikipedia.org/wiki/Strong_and_weak_typing) and  [interpreted language](https://en.wikipedia.org/wiki/Interpreted_language#:~:text=An%20interpreted%20language%20is%20a,program%20into%20machine%2Dlanguage%20instructions.), that executes code to generate sounds. In order to execute sounds on different operative systems, it needs to "connect" with different sound systems and drivers.

To simplify this communication, *ChordScript* uses [Jack Audio Connection Kit](https://jackaudio.org/). It works as a server mounted over current OS sound diver, and *ChordScript* connects to it as a client. For this reason, when you install CS you also install Jack. This architecture, does not only makes *ChordScript* able to run on different OS, but also offers the possibility to work with [low latency](https://en.wikipedia.org/wiki/Latency_(audio)) audio generation.

So, CS allows you to trigger pre-recorded samples, synthesize sounds using basic functions and apply some effects on this sounds, using programming as interface.

For this reasons, *ChordScript* can be a good alternative for [live coding](https://en.wikipedia.org/wiki/Live_coding), [creative coding](https://en.wikipedia.org/wiki/Creative_coding), [algorithmic composition](https://en.wikipedia.org/wiki/Algorithmic_composition) or for any musician/programmer who wants to use programming as a powerful instrument for composition, giving also the possibility to record and store it as a .wav file.

### Demo examples

There are some code examples that you can copy and paste in your ChordScript IDE and then modify or play to understand or take as a base for your compositions. If you want to install the IDE go to the [ChordScript Page](https://antiloope.github.io/ChordScriptPage/)

## Data types and methods

### Basic types

### Playables

### <a id="types-examples">Examples</a>

## Flow control

### FOR statement

#### <a id="for-examples">Examples</a>

### IF statement

#### <a id="if-examples">Examples</a>

## Functions

### Definition

### <a id="functions-examples">Examples</a>

## Synthesis

### Concepts

### Operations

### <a id="synthesis-examples">Examples</a>
