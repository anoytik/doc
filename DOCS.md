# Frontend Integration Guide - WebSocket Message API

This document provides comprehensive instructions for frontend developers to integrate with the WebSocket Message API for real-time communication.

## Table of Contents

1. [Overview](#overview)
2. [WebSocket Connection](#websocket-connection)
3. [Message Format](#message-format)
4. [Receiving Messages](#receiving-messages)
5. [Sending Messages](#sending-messages)
6. [Error Handling](#error-handling)
7. [Examples](#examples)
8. [Best Practices](#best-practices)
9. [Testing](#testing)

## Overview

The WebSocket Message API enables real-time bidirectional communication between your frontend application and the backend services. It supports:

- **Real-time chat messages**
- **System notifications**
- **User alerts**
- **Multi-tab synchronization**
- **Connection status monitoring**

## WebSocket Connection

### Connection URL

```javascript
// Development
const wsUrl = 'ws://localhost:8080/ws/chat?clientId=YOUR_CLIENT_ID';

// Production (replace with your domain)
const wsUrl = 'wss://your-domain.com/ws/chat?clientId=YOUR_CLIENT_ID';
```

### Establishing Connection

```javascript
class WebSocketClient {
    constructor(clientId) {
        this.clientId = clientId;
        this.ws = null;
        this.isConnected = false;
        this.reconnectAttempts = 0;
        this.maxReconnectAttempts = 5;
        this.reconnectDelay = 1000; // 1 second
    }

    connect() {
        try {
            const wsUrl = `ws://localhost:8080/ws/chat?clientId=${this.clientId}`;
            this.ws = new WebSocket(wsUrl);

            this.ws.onopen = () => {
                console.log('WebSocket connected successfully');
                this.isConnected = true;
                this.reconnectAttempts = 0;
                this.onConnectionEstablished();
            };

            this.ws.onmessage = (event) => {
                this.handleMessage(event.data);
            };

            this.ws.onclose = (event) => {
                console.log('WebSocket connection closed:', event.code, event.reason);
                this.isConnected = false;
                this.onConnectionClosed(event);
                this.attemptReconnect();
            };

            this.ws.onerror = (error) => {
                console.error('WebSocket error:', error);
                this.onError(error);
            };

        } catch (error) {
            console.error('Failed to create WebSocket connection:', error);
        }
    }

    disconnect() {
        if (this.ws) {
            this.ws.close(1000, 'User initiated disconnect');
        }
    }

    attemptReconnect() {
        if (this.reconnectAttempts < this.maxReconnectAttempts) {
            this.reconnectAttempts++;
            console.log(`Attempting to reconnect... (${this.reconnectAttempts}/${this.maxReconnectAttempts})`);
            
            setTimeout(() => {
                this.connect();
            }, this.reconnectDelay * this.reconnectAttempts);
        } else {
            console.error('Max reconnection attempts reached');
        }
    }

    // Override these methods in your implementation
    onConnectionEstablished() {
        console.log('Connection established - override this method');
    }

    onConnectionClosed(event) {
        console.log('Connection closed - override this method');
    }

    onError(error) {
        console.error('WebSocket error - override this method');
    }
}
```

## Message Format

### Incoming Messages

All incoming messages follow this JSON structure:

```javascript
{
    "type": "message_type",
    "sender": "sender_id",
    "message": "message_content",
    "timestamp": 1640995200000
}
```

### Message Types

| Type | Description | Example |
|------|-------------|---------|
| `welcome` | Connection welcome message | `{"type": "welcome", "sender": "Chat Service", "message": "Connected successfully. You have 2 active tab(s)."}`
| `chat` | Chat message from user | `{"type": "chat", "sender": "user123", "message": "Hello world!"}`
| `notification` | System notification | `{"type": "notification", "sender": "System", "message": "{\"title\":\"Order Update\",\"content\":\"Your order has been shipped\"}"}`
| `alert` | System alert | `{"type": "alert", "sender": "System", "message": "{\"type\":\"warning\",\"message\":\"Session expiring soon\"}"}`
| `sync` | Tab synchronization | `{"type": "sync", "sender": "Server", "message": "Message synchronized across tabs"}`
| `tab_connected` | New tab connected | `{"type": "tab_connected", "sender": "Server", "message": "New tab connected. Total active tabs: 3"}`
| `tab_disconnected` | Tab disconnected | `{"type": "tab_disconnected", "sender": "Server", "message": "Tab closed. Remaining active tabs: 2"}`
| `ping` | Keep-alive ping | `{"type": "ping", "sender": "Server", "message": "1640995200000"}`
| `ack` | Message acknowledgment | `{"type": "ack", "sender": "Server", "message": "Message synchronized across all tabs"}`
| `error` | Error message | `{"type": "error", "sender": "Server", "message": "Message too large"}`

### Outgoing Messages

When sending messages, use this format:

```javascript
{
    "type": "chat",
    "message": "Your message content",
    "timestamp": Date.now()
}
```

## Receiving Messages

### Message Handler

```javascript
handleMessage(data) {
    try {
        const message = JSON.parse(data);
        
        switch (message.type) {
            case 'welcome':
                this.handleWelcome(message);
                break;
                
            case 'chat':
                this.handleChatMessage(message);
                break;
                
            case 'notification':
                this.handleNotification(message);
                break;
                
            case 'alert':
                this.handleAlert(message);
                break;
                
            case 'sync':
                this.handleSync(message);
                break;
                
            case 'tab_connected':
                this.handleTabConnected(message);
                break;
                
            case 'tab_disconnected':
                this.handleTabDisconnected(message);
                break;
                
            case 'ping':
                this.handlePing(message);
                break;
                
            case 'ack':
                this.handleAck(message);
                break;
                
            case 'error':
                this.handleError(message);
                break;
                
            default:
                console.warn('Unknown message type:', message.type);
        }
        
    } catch (error) {
        console.error('Error parsing message:', error, data);
    }
}

// Message handlers - override these in your implementation
handleWelcome(message) {
    console.log('Welcome message:', message.message);
    // Show welcome notification
    this.showNotification('Connected', message.message, 'success');
}

handleChatMessage(message) {
    console.log('Chat message from', message.sender, ':', message.message);
    // Add message to chat UI
    this.addMessageToChat(message.sender, message.message);
}

handleNotification(message) {
    try {
        const notification = JSON.parse(message.message);
        console.log('Notification:', notification.title, notification.content);
        // Show notification in UI
        this.showNotification(notification.title, notification.content, 'info');
    } catch (error) {
        console.error('Error parsing notification:', error);
    }
}

handleAlert(message) {
    try {
        const alert = JSON.parse(message.message);
        console.log('Alert:', alert.type, alert.message);
        // Show alert in UI
        this.showAlert(alert.type, alert.message);
    } catch (error) {
        console.error('Error parsing alert:', error);
    }
}

handleSync(message) {
    console.log('Sync message:', message.message);
    // Handle synchronization if needed
}

handleTabConnected(message) {
    console.log('Tab connected:', message.message);
    // Update tab count in UI
    this.updateTabCount(message.message);
}

handleTabDisconnected(message) {
    console.log('Tab disconnected:', message.message);
    // Update tab count in UI
    this.updateTabCount(message.message);
}

handlePing(message) {
    // Send pong response
    this.sendPong();
}

handleAck(message) {
    console.log('Message acknowledged:', message.message);
    // Handle acknowledgment if needed
}

handleError(message) {
    console.error('Server error:', message.message);
    // Show error in UI
    this.showError(message.message);
}
```

## Sending Messages

### Send Chat Message

```javascript
sendMessage(messageText) {
    if (!this.isConnected) {
        console.error('WebSocket is not connected');
        return false;
    }

    const message = {
        type: 'chat',
        message: messageText,
        timestamp: Date.now()
    };

    try {
        this.ws.send(JSON.stringify(message));
        return true;
    } catch (error) {
        console.error('Error sending message:', error);
        return false;
    }
}

// Send pong response to ping
sendPong() {
    const pongMessage = {
        type: 'pong',
        timestamp: Date.now()
    };
    
    try {
        this.ws.send(JSON.stringify(pongMessage));
    } catch (error) {
        console.error('Error sending pong:', error);
    }
}
```

## Error Handling

### Connection Error Handling

```javascript
class WebSocketErrorHandler {
    static handleConnectionError(error, client) {
        console.error('Connection error:', error);
        
        // Show user-friendly error message
        client.showError('Connection lost. Attempting to reconnect...');
        
        // Log error for debugging
        this.logError('Connection error', error);
    }

    static handleMessageError(error, message) {
        console.error('Message handling error:', error);
        
        // Show user-friendly error message
        client.showError('Error processing message');
        
        // Log error for debugging
        this.logError('Message error', error, { message });
    }

    static logError(type, error, context = {}) {
        // Send error to logging service
        const errorLog = {
            type,
            error: error.message,
            stack: error.stack,
            timestamp: Date.now(),
            context
        };
        
        // You can send this to your error tracking service
        console.error('Error log:', errorLog);
    }
}
```

## Examples

### Complete React Component Example

```jsx
import React, { useEffect, useState, useRef } from 'react';

const ChatComponent = ({ clientId }) => {
    const [messages, setMessages] = useState([]);
    const [isConnected, setIsConnected] = useState(false);
    const [inputMessage, setInputMessage] = useState('');
    const [tabCount, setTabCount] = useState(1);
    const wsRef = useRef(null);

    useEffect(() => {
        // Initialize WebSocket connection
        const wsClient = new WebSocketClient(clientId);
        
        // Override message handlers
        wsClient.handleChatMessage = (message) => {
            setMessages(prev => [...prev, {
                id: Date.now(),
                sender: message.sender,
                content: message.message,
                timestamp: message.timestamp
            }]);
        };

        wsClient.handleWelcome = (message) => {
            setMessages(prev => [...prev, {
                id: Date.now(),
                sender: 'System',
                content: message.message,
                timestamp: message.timestamp,
                isSystem: true
            }]);
        };

        wsClient.handleTabConnected = (message) => {
            const count = parseInt(message.message.match(/\d+/)[0]);
            setTabCount(count);
        };

        wsClient.handleTabDisconnected = (message) => {
            const count = parseInt(message.message.match(/\d+/)[0]);
            setTabCount(count);
        };

        wsClient.onConnectionEstablished = () => {
            setIsConnected(true);
        };

        wsClient.onConnectionClosed = () => {
            setIsConnected(false);
        };

        wsClient.connect();
        wsRef.current = wsClient;

        return () => {
            wsClient.disconnect();
        };
    }, [clientId]);

    const sendMessage = () => {
        if (inputMessage.trim() && wsRef.current) {
            const success = wsRef.current.sendMessage(inputMessage);
            if (success) {
                setInputMessage('');
            }
        }
    };

    const handleKeyPress = (e) => {
        if (e.key === 'Enter') {
            sendMessage();
        }
    };

    return (
        <div className="chat-container">
            <div className="chat-header">
                <h3>Chat ({tabCount} tabs)</h3>
                <div className={`connection-status ${isConnected ? 'connected' : 'disconnected'}`}>
                    {isConnected ? 'Connected' : 'Disconnected'}
                </div>
            </div>

            <div className="messages-container">
                {messages.map(message => (
                    <div key={message.id} className={`message ${message.isSystem ? 'system' : ''}`}>
                        <span className="sender">{message.sender}:</span>
                        <span className="content">{message.content}</span>
                        <span className="timestamp">
                            {new Date(message.timestamp).toLocaleTimeString()}
                        </span>
                    </div>
                ))}
            </div>

            <div className="input-container">
                <input
                    type="text"
                    value={inputMessage}
                    onChange={(e) => setInputMessage(e.target.value)}
                    onKeyPress={handleKeyPress}
                    placeholder="Type your message..."
                    disabled={!isConnected}
                />
                <button onClick={sendMessage} disabled={!isConnected || !inputMessage.trim()}>
                    Send
                </button>
            </div>
        </div>
    );
};

export default ChatComponent;
```

### Vue.js Component Example

```vue
<template>
  <div class="chat-container">
    <div class="chat-header">
      <h3>Chat ({{ tabCount }} tabs)</h3>
      <div :class="['connection-status', isConnected ? 'connected' : 'disconnected']">
        {{ isConnected ? 'Connected' : 'Disconnected' }}
      </div>
    </div>

    <div class="messages-container" ref="messagesContainer">
      <div
        v-for="message in messages"
        :key="message.id"
        :class="['message', message.isSystem ? 'system' : '']"
      >
        <span class="sender">{{ message.sender }}:</span>
        <span class="content">{{ message.content }}</span>
        <span class="timestamp">{{ formatTime(message.timestamp) }}</span>
      </div>
    </div>

    <div class="input-container">
      <input
        v-model="inputMessage"
        @keyup.enter="sendMessage"
        placeholder="Type your message..."
        :disabled="!isConnected"
      />
      <button @click="sendMessage" :disabled="!isConnected || !inputMessage.trim()">
        Send
      </button>
    </div>
  </div>
</template>

<script>
import { WebSocketClient } from './WebSocketClient';

export default {
  name: 'ChatComponent',
  props: {
    clientId: {
      type: String,
      required: true
    }
  },
  data() {
    return {
      messages: [],
      isConnected: false,
      inputMessage: '',
      tabCount: 1,
      wsClient: null
    };
  },
  mounted() {
    this.initializeWebSocket();
  },
  beforeDestroy() {
    if (this.wsClient) {
      this.wsClient.disconnect();
    }
  },
  methods: {
    initializeWebSocket() {
      this.wsClient = new WebSocketClient(this.clientId);
      
      // Override message handlers
      this.wsClient.handleChatMessage = this.handleChatMessage;
      this.wsClient.handleWelcome = this.handleWelcome;
      this.wsClient.handleTabConnected = this.handleTabConnected;
      this.wsClient.handleTabDisconnected = this.handleTabDisconnected;
      this.wsClient.onConnectionEstablished = () => this.isConnected = true;
      this.wsClient.onConnectionClosed = () => this.isConnected = false;
      
      this.wsClient.connect();
    },

    handleChatMessage(message) {
      this.messages.push({
        id: Date.now(),
        sender: message.sender,
        content: message.message,
        timestamp: message.timestamp
      });
      this.scrollToBottom();
    },

    handleWelcome(message) {
      this.messages.push({
        id: Date.now(),
        sender: 'System',
        content: message.message,
        timestamp: message.timestamp,
        isSystem: true
      });
      this.scrollToBottom();
    },

    handleTabConnected(message) {
      const count = parseInt(message.message.match(/\d+/)[0]);
      this.tabCount = count;
    },

    handleTabDisconnected(message) {
      const count = parseInt(message.message.match(/\d+/)[0]);
      this.tabCount = count;
    },

    sendMessage() {
      if (this.inputMessage.trim() && this.wsClient) {
        const success = this.wsClient.sendMessage(this.inputMessage);
        if (success) {
          this.inputMessage = '';
        }
      }
    },

    scrollToBottom() {
      this.$nextTick(() => {
        const container = this.$refs.messagesContainer;
        container.scrollTop = container.scrollHeight;
      });
    },

    formatTime(timestamp) {
      return new Date(timestamp).toLocaleTimeString();
    }
  }
};
</script>
```

## Best Practices

### 1. Connection Management

```javascript
// Always check connection status before sending
if (!this.isConnected) {
    console.warn('WebSocket not connected');
    return false;
}

// Implement automatic reconnection
// Handle connection errors gracefully
// Show connection status to users
```

### 2. Message Handling

```javascript
// Always validate message format
// Handle parsing errors gracefully
// Log unknown message types for debugging
// Implement message queuing for offline scenarios
```

### 3. Error Handling

```javascript
// Show user-friendly error messages
// Log detailed errors for debugging
// Implement retry mechanisms
// Handle network timeouts
```

### 4. Performance

```javascript
// Limit message size
// Implement message throttling
// Use efficient DOM updates
// Clean up event listeners
```

## Testing

### Manual Testing

```javascript
// Test connection
const client = new WebSocketClient('test-user-123');
client.connect();

// Test message sending
client.sendMessage('Hello, world!');

// Test reconnection
client.disconnect();
// Wait a moment, then reconnect
setTimeout(() => client.connect(), 2000);
```

### Automated Testing

```javascript
// Mock WebSocket for testing
class MockWebSocket {
    constructor(url) {
        this.url = url;
        this.readyState = WebSocket.CONNECTING;
        setTimeout(() => {
            this.readyState = WebSocket.OPEN;
            this.onopen && this.onopen();
        }, 100);
    }

    send(data) {
        // Simulate message handling
        const message = JSON.parse(data);
        if (message.type === 'chat') {
            // Echo back the message
            setTimeout(() => {
                this.onmessage && this.onmessage({
                    data: JSON.stringify({
                        type: 'chat',
                        sender: 'test-user-123',
                        message: message.message,
                        timestamp: Date.now()
                    })
                });
            }, 100);
        }
    }

    close() {
        this.readyState = WebSocket.CLOSED;
        this.onclose && this.onclose({ code: 1000, reason: 'Test close' });
    }
}

// Use in tests
global.WebSocket = MockWebSocket;
```

### Browser Testing

```javascript
// Test in different browsers
// Test with multiple tabs
// Test network interruptions
// Test with slow connections
```

## Troubleshooting

### Common Issues

1. **Connection fails**
   - Check URL format
   - Verify client ID
   - Check network connectivity
   - Verify server is running

2. **Messages not received**
   - Check message format
   - Verify connection status
   - Check browser console for errors
   - Verify message handlers are implemented

3. **Reconnection issues**
   - Check reconnection logic
   - Verify max attempts setting
   - Check network stability
   - Monitor server logs

### Debug Mode

```javascript
// Enable debug logging
class WebSocketClient {
    constructor(clientId, debug = false) {
        this.debug = debug;
        // ... rest of constructor
    }

    log(message, ...args) {
        if (this.debug) {
            console.log(`[WebSocket] ${message}`, ...args);
        }
    }

    connect() {
        this.log('Attempting to connect...');
        // ... connection logic
    }
}
```

This documentation provides everything frontend developers need to integrate with the WebSocket Message API effectively.
