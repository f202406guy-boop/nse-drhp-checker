# DRHP Compliance Checker

A tool that reads a draft IPO prospectus (a DRHP) and checks it against SEBI's disclosure rules. I built it during my internship at the National Stock Exchange of India (NSE) in summer 2026, and it is in use there.

## What it does

- Reads a prospectus of 400 to 600 pages, fully offline.
- Goes through the rules one by one and says whether the document meets each one, misses it, or doesn't need it.
- Shows the page and the exact sentence behind every answer, so a person can check it.

## How it works

1. It splits the document into sections and tables.
2. For each rule it finds the passages that matter, by combining exact matches, keyword search and meaning-based search.
3. A language model on local hardware reads those passages and answers. A second pass rechecks the doubtful ones.
4. Every quote is compared with the original text. If it isn't there word for word, it is dropped.

## Result

On a prospectus it had never seen, it got 41 of 43 checks right (95%), up from 81% in an earlier version.

Built with Python, LangGraph, FastAPI and PostgreSQL.

## Where is the code?

The code is private because it was built for NSE. I'm happy to walk you through how it works.
