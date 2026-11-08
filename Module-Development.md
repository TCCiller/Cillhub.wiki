# Module Development

Cillhub includes an extensible module engine that allows server administrators and developers to build custom bot commands, automations, game integrations, moderation tools, and interactive UI panels.

---

## Sandbox & Execution Model

Modules run inside a secure WebAssembly sandbox powered by **QuickJS-ng**:
* **No Direct OS Access**: Modules cannot access the host filesystem, process environment, or arbitrary network sockets.
* **Granular Capabilities**: Every interaction (e.g. sending messages, listening to reactions, opening HTTP outgoing requests) must be declared in the module's manifest and granted by the server administrator upon installation.
* **Deterministic Resource Limits**: Execution time and memory consumption are strictly capped per invocation to prevent denial of service.

---

## Anatomy of a Module

A module is distributed as a directory containing:
* **`manifest.json`**: Describes the module, required capabilities, settings schema, and entry points.
* **`index.js`**: Main execution script containing event handlers and slash commands.
* **`README.md`** (optional): Documentation displayed in the module store.

### Sample `manifest.json`:
```json
{
  "id": "welcome-greeter",
  "name": "Welcome Greeter",
  "version": "1.0.0",
  "description": "Automatically greets new members and assigns initial roles.",
  "author": "Community Developer",
  "entry": "index.js",
  "capabilities": [
    "events.guild_member_add",
    "messages.send",
    "roles.assign"
  ],
  "settings": {
    "welcome_channel": { "type": "channel", "label": "Welcome Channel" },
    "welcome_message": { "type": "string", "default": "Welcome to the server, {user}!" }
  }
}
```

### Sample `index.js`:
```js
export default function init(api) {
  api.on('guild_member_add', async (event) => {
    const channelId = api.settings.get('welcome_channel');
    const template = api.settings.get('welcome_message') || 'Welcome, {user}!';
    
    if (channelId) {
      const text = template.replace('{user}', `<@${event.user.id}>`);
      await api.messages.send(channelId, { content: text });
    }
  });

  api.commands.register({
    name: 'ping',
    description: 'Check module response latency',
    execute: async (interaction) => {
      await interaction.reply({ content: 'Pong! 🏓', ephemeral: true });
    }
  });
}
```

---

## Installing Modules on your Server

1. Open your Cillhub web or desktop client.
2. Go to **Server Settings &rarr; Modules & Integrations**.
3. Browse the Module Store or choose **Install from ZIP / URL**.
4. Review the requested capabilities and click **Approve & Install**.
