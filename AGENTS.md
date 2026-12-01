# One Idea, Three Posts

## Overview

This n8n workflow takes a single `idea` and `tone` as input and generates three platform-specific social media drafts (`linkedin`, `x`, and `instagram`) in structured JSON format. It includes a JavaScript validation node that throws an explicit error if the X post is 280 characters or longer.

## Model Used

- **Model:** Google Gemini (`gemini-3-flash-preview`)

## How to Run

1. Import the exported workflow `.json` file into n8n.
2. Configure your Google Gemini API credential in the **Google Gemini Chat Model** node.
3. Open the **Edit Fields** node and set your desired `idea` and `tone` strings.
4. Click **Execute** to generate and validate the three posts.

## Prompt

Role: You are an expert social media copywriter.
Task: Take the provided idea and tone, and write three tailored social media posts for LinkedIn, X, and Instagram.
Format: Return valid JSON with three fields: linkedin, x, and instagram.

- linkedin: Professional style, structured as a few short paragraphs.
- x: Punchy and engaging, strictly under 280 characters including spaces and hashtags.
- instagram: Engaging caption tailored for visual storytelling, ending with relevant hashtags.

Idea: {{ $json.idea }}
Tone: {{ $json.tone }}
