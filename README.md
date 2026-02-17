import socket
import threading
from cryptography.fernet import Fernet

HOST = '0.0.0.0'
PORT = 5000

key = Fernet.generate_key()
cipher = Fernet(key)

clients = []

def handle_client(conn, addr):
    print(f"[NEW CONNECTION] {addr}")
    conn.send(key)

    while True:
        try:
            encrypted_msg = conn.recv(1024)
            if not encrypted_msg:
                break
            message = cipher.decrypt(encrypted_msg).decode()
            print(f"[{addr}] {message}")

            broadcast(encrypted_msg, conn)

        except:
            break

    conn.close()
    clients.remove(conn)
    print(f"[DISCONNECTED] {addr}")

def broadcast(message, sender):
    for client in clients:
        if client != sender:
            try:
                client.send(message)
            except:
                pass

def main():
    server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    server.bind((HOST, PORT))
    server.listen()

    print(f"[LISTENING] Server running on port {PORT}")

    while True:
        conn, addr = server.accept()
        clients.append(conn)
        thread = threading.Thread(target=handle_client, args=(conn, addr))
        thread.start()

if __name__ == "__main__":
    main()
