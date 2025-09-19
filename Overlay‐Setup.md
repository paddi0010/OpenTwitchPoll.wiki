# Overlay Setup

The overlay allows you to display polls visually on your stream.  

### Step 1: Start the Overlay Server
When you run the bot, the overlay server starts automatically on **port 4000**.  

### Step 2: Add Browser Source in OBS
1. Open OBS  
2. Add a new **Browser Source**  
3. Set the URL to: `http://localhost:4000`
4. Adjust width/height to fit your stream design  

### Step 3: Test
- Start a poll with `!poll <question>? <options>`  
- The overlay should update live in OBS.  
