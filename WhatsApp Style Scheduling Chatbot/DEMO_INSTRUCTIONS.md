# Demo Instructions - Driving Lesson Scheduler

## Quick Start (30 seconds)

1. Open `driving-scheduler-enhanced.html` in Chrome, Firefox, or Safari
2. You'll see a WhatsApp-like interface with 5 students
3. Click "🤖 Run Demo: Multi-Step Coordination" to see the full workflow
4. Watch the bot coordinate between students automatically

That's it! The demo runs automatically.

---

## Detailed Demo Walkthrough

### Scenario 1: Simple Reschedule (2 minutes)

**What Happens:**
1. Olivia (student #3) wants to reschedule from Tuesday 9 AM to Wednesday 11 AM
2. Bot checks if Wednesday 11 AM is available
3. Since it's free, bot confirms the booking immediately
4. Calendar updates in real-time

**How to Run:**
1. Click **"📅 Run Demo: Simple Reschedule"** button
2. Watch the chat area - you'll see:
   - Olivia's message appear
   - Bot typing indicator
   - Bot's response
   - Calendar update on the right

**What to Notice:**
- Typing indicators add realism
- Calendar grid updates automatically
- Student's slot in sidebar changes
- Status message at bottom updates

---

### Scenario 2: Multi-Student Coordination (3 minutes)

**What Happens:**
1. Emma wants to reschedule from Monday 9 AM to Thursday 3 PM
2. But Thursday 3 PM is currently Noah's slot
3. Bot automatically contacts Noah in his chat
4. Noah agrees to swap to Monday 9 AM
5. Bot confirms with both students
6. Both calendars update automatically
7. Noah then starts a new conversation asking about rescheduling

**How to Run:**
1. Click **"🤖 Run Demo: Multi-Step Coordination"** button
2. Watch carefully - the chat will switch between students:
   - Starts with Emma's request
   - Switches to Noah's chat to ask him
   - Noah responds "yes"
   - Switches back to Emma to confirm
   - Noah sends a new message

**What to Notice:**
- Sidebar highlights active conversation
- System messages explain what's happening
- Multiple back-and-forth exchanges
- Calendar shows both students' slots swapped
- Noah can continue messaging (no 2-message limit!)

---

### Scenario 3: Manual Testing (Interactive)

**Test the Chat Yourself:**

1. **Select a student** from the sidebar (click any name)

2. **Type a message** in the input field at the bottom. Try these:

   **Rescheduling Requests:**
   - "I need to reschedule my lesson"
   - "Can I change my Monday slot?"
   - "Is Thursday 2 PM available?"

   **Confirmations:**
   - "Yes, that works for me"
   - "Sure, Monday is fine"
   - "No problem"

   **Rejections:**
   - "No, I can't do that time"
   - "That doesn't work for me"
   - "I'm not available then"

   **Questions:**
   - "When are you available?"
   - "What times do you have open?"
   - "Can you show me options?"

3. **The bot responds intelligently** based on your message content

4. **Keep chatting** - there's no message limit! Have a full conversation.

---

### Scenario 4: Explore the Interface

**Student List (Left Sidebar):**
- Click different students to see their conversations
- Notice unread badges for new messages
- See last message preview

**Calendar Panel (Right Side):**
- Shows all booked slots for the week
- Hover over colored slots to see student names
- Legend explains the color coding
- Scroll to see Google Calendar integration info

**Student Calendar View:**
- Shows selected student's schedule
- Lists their unavailable times
- "Request Reschedule" button pre-fills message

**Control Buttons:**
- 🔄 **Reset All** - Clears everything, starts fresh
- 💾 **Export Data** - Downloads JSON with all calendar data
- 📊 **Show Calendar Data** - Logs to browser console

---

## What to Look For

### ✅ Features Working Correctly

1. **Multi-Turn Conversations**
   - You can send unlimited messages
   - Bot responds contextually every time
   - No artificial limits

2. **Calendar Coordination**
   - Bot checks actual availability
   - Won't double-book slots
   - Updates multiple calendars atomically

3. **Realistic Behavior**
   - Students have different availability
   - Some times are blocked (work, class, etc.)
   - Bot finds alternatives when needed

4. **UX Polish**
   - Smooth animations
   - Typing indicators
   - Real-time updates
   - Status messages

### 🎯 Key Interactions to Test

1. **Send 5+ messages to one student** - prove no limit
2. **Run complex demo, then click another student** - conversations are isolated
3. **Export data** - see the Google Calendar-ready structure
4. **Reset and try manual rescheduling** - type your own requests

---

## Understanding the Data

### Student Profiles

**Emma Johnson** (emma.johnson.driving@gmail.com)
- Current: Monday 9 AM
- Unavailable: Tuesday afternoons (has classes)

**Noah Williams** (noah.williams.driving@gmail.com)
- Current: Thursday 3 PM
- Unavailable: Monday mornings (works)

**Olivia Brown** (olivia.brown.driving@gmail.com)
- Current: Tuesday 9 AM
- Unavailable: Wednesday afternoons (appointments)

**Liam Davis** (liam.davis.driving@gmail.com)
- Current: Wednesday 10 AM
- Unavailable: Thursday/Friday mornings (prefers afternoons)

**Sophia Miller** (sophia.miller.driving@gmail.com)
- Current: Friday 2 PM
- Unavailable: Friday evenings

### Week Schedule

```
        Mon    Tue    Wed    Thu    Fri
09:00   Emma   Olivia  -      -      -
10:00    -      -     Liam    -      -
11:00    -      -      -      -      -
13:00    -      -      -      -      -
14:00    -      -      -      -    Sophia
15:00    -      -      -    Noah    -
16:00    -      -      -      -      -
17:00    -      -      -      -      -
```

---

## Troubleshooting

**Nothing happens when I click demo buttons?**
- Check browser console for errors (F12)
- Make sure JavaScript is enabled
- Try refreshing the page

**Calendar doesn't update?**
- This is expected during demo - wait for it to finish
- Manual messages update instantly

**Can't type messages?**
- Make sure you've selected a student first
- Click any student in the sidebar

**Want to start over?**
- Click "🔄 Reset All" button
- This clears all messages and resets calendars

---

## Advanced Testing

### Test Edge Cases

1. **Request an unavailable time:**
   - Emma: "I want Tuesday 2 PM"
   - Bot should refuse (Emma unavailable then)

2. **Request a booked time:**
   - Liam: "Can I get Thursday 3 PM?"
   - Bot should coordinate with Noah

3. **Spam the same request:**
   - Send same reschedule 3 times fast
   - Bot handles gracefully

4. **Switch students mid-demo:**
   - Start complex demo
   - Click another student while it runs
   - Conversations stay separate

### Export and Inspect

1. Click "💾 Export Data"
2. Open the downloaded JSON file
3. You'll see:
   - All 5 student profiles
   - Their calendar IDs
   - Current bookings
   - Unavailable times
   - Full conversation history
   - Timestamps for everything

This structure is ready to be sent to Google Calendar API!

---

## Performance Notes

- All operations are instant (simulated delays for realism)
- No network calls (everything is local)
- Works offline
- No data is stored (resets on page refresh)

---

## Next Steps After Demo

1. **Check README.md** for full technical documentation
2. **Check TECHNICAL_NOTES.md** for implementation details
3. **Review exported JSON** to see data structure
4. **Ask questions!** I'm happy to explain any part of the system

---

## Support

If anything doesn't work as expected:
1. Check browser console (F12) for errors
2. Try in a different browser
3. Make sure you're using a modern browser (Chrome 90+, Firefox 88+, Safari 14+)
4. Refresh the page and try again

**Tested on:**
- Chrome 120+
- Firefox 120+
- Safari 17+
- Edge 120+

Enjoy exploring the demo! 🚗📅
