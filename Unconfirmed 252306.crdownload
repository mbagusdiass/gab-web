const express = require('express');
const app = express();
const http = require('http').createServer(app);
const io = require('socket.io')(http, {
    cors: {
        origin: "*",
        methods: ["GET", "POST"]
    }
});

const PORT = process.env.PORT || 3000;

// Menyimpan data room
const rooms = new Map();

app.use(express.static('.'));

app.get('/', (req, res) => {
    res.sendFile(__dirname + '/voice-chat-full.html');
});

io.on('connection', (socket) => {
    console.log('User connected:', socket.id);

    // Join room
    socket.on('join-room', ({ roomCode, username }) => {
        socket.join(roomCode);
        socket.username = username;
        socket.currentRoom = roomCode;

        // Simpan data room
        if (!rooms.has(roomCode)) {
            rooms.set(roomCode, new Set());
        }
        rooms.get(roomCode).add({ id: socket.id, username });

        // Notify existing users
        socket.to(roomCode).emit('user-joined', { 
            userId: socket.id, 
            username 
        });

        // Send list of existing users to the new user
        const existingUsers = Array.from(rooms.get(roomCode))
            .filter(user => user.id !== socket.id)
            .map(user => ({ userId: user.id, username: user.username }));
        
        socket.emit('existing-users', existingUsers);

        console.log(`${username} joined room ${roomCode}`);
    });

    // WebRTC signaling
    socket.on('offer', ({ offer, to }) => {
        socket.to(to).emit('offer', { 
            offer, 
            from: socket.id,
            username: socket.username 
        });
    });

    socket.on('answer', ({ answer, to }) => {
        socket.to(to).emit('answer', { 
            answer, 
            from: socket.id 
        });
    });

    socket.on('ice-candidate', ({ candidate, to }) => {
        socket.to(to).emit('ice-candidate', { 
            candidate, 
            from: socket.id 
        });
    });

    // Disconnect
    socket.on('disconnect', () => {
        console.log('User disconnected:', socket.id);
        
        if (socket.currentRoom && rooms.has(socket.currentRoom)) {
            const room = rooms.get(socket.currentRoom);
            room.forEach(user => {
                if (user.id === socket.id) {
                    room.delete(user);
                }
            });

            if (room.size === 0) {
                rooms.delete(socket.currentRoom);
            }

            socket.to(socket.currentRoom).emit('user-left', { 
                userId: socket.id,
                username: socket.username 
            });
        }
    });
});

http.listen(PORT, () => {
    console.log(`🎙️ Voice Chat Server running on http://localhost:${PORT}`);
    console.log('Share this URL with your friends to voice chat together!');
});
