# Demetria — Recommended Telephony & AI Stack (Cost-Optimized)

Monthly recurring target: well under $200/month, sub-second conversational latency.
- Telephony & SIP Trunking: Twilio Programmable Voice (~$1.15/mo for a local 804 number + ~$0.014/min for inbound voice/Media Streams).
- Setup: Forward the main restaurant line (804) 693-3851 to the Twilio number during peak rush hours, or use Twilio as the primary intake line with a fallback ring-through to the front counter.
- Speech-to-Text: Deepgram Nova-2 (~$0.0043/min). Handles noisy kitchen backgrounds, regional accents, and rapid item listing.
- Reasoning & Order Logic (LLM): Local option (zero API cost): Gemma 4 via Google AI Edge Gallery / Ollama on local hardware, exposed via a local MCP server and Cloudflare Tunnel. Cloud fallback (high concurrency): Gemini 2.5 Flash via OpenRouter or Vertex AI (~$0.001-$0.003 per call).
- Text-to-Speech: ElevenLabs (Flash v2.5, ~75ms latency) or Deepgram Aura (~$0.015/min).
- POS / Receipt Output: Webhook bridge sending finalized JSON payloads to the MenuSifu / ChowNow catalog schema, printing to the Epson thermal receipt printer via ESC/POS.
- Estimated monthly run cost at ~1,500 call minutes/month: ~$45-$65/month.

# Core Call Flow & Guardrails (Demetria System Prompt Rules)

1. Greeting & Hours Check: Open hours greeting: 'Thank you for calling No. 1 Chinese Restaurant in Gloucester. I'm Demetria, your automated ordering assistant. Would you like to place an order for pickup?' Closed hours (Mondays / outside Tue-Thu 10:30 AM-10:00 PM, Fri-Sat 10:30 AM-10:30 PM, Sun 11:00 AM-9:30 PM): inform the caller of opening hours and end the call cleanly without taking orders.
2. Strict Menu & Modifier Enforcement: Zero hallucination — only accept items in the verified MenuSifu/ChowNow JSON catalog. Hard constraints: dumplings are pork-only (politely decline chicken/beef dumpling requests); enforce valid combination platter sides (pork fried rice/white rice and egg roll). Clarification prompts: ask size (Pint vs. Quart) and spice level if omitted.
3. Order Verification & Gloucester Tax: Read back every line item, modification, and estimated prep time (e.g., 15-20 minutes). Compute subtotal + exact Gloucester County, VA meals/sales tax and state the final total. Capture caller's first name and confirm caller ID phone number.
4. Escalation Triggers (TRANSFER_COUNTER): Immediately transfer to the front counter if the caller asks about an existing delivery driver, reports a missing item from a previous order, requests custom allergen accommodations not covered in the menu, or repeats an unrecognized item twice.

# Next Steps to Deploy
1. Twilio + Python FastAPI WebSocket Bridge: starter code connecting Twilio Media Streams, Deepgram STT, and the local/cloud LLM.
2. Master System Prompt & Menu Schema: the exact zero-deviation system prompt with the MenuSifu item list, combo rules, and Gloucester tax rate.
3. Epson Thermal Printer Webhook: local listener script formatting confirmed JSON orders into ESC/POS kitchen tickets.
