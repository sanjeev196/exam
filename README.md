1,PF CALCULATION
server:
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
 
int main() {
    int server_fd, new_socket;
    struct sockaddr_in address;
    int addrlen = sizeof(address);
    float basic, hra, da, pt, epf, netsalary;
 
    // Create socket
    server_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (server_fd < 0) {
        perror("Socket creation failed");
        exit(1);
	}
 
    // Bind socket to port
    address.sin_family = AF_INET;
    address.sin_addr.s_addr = INADDR_ANY;
    address.sin_port = htons(PORT);
 
    if (bind(server_fd, (struct sockaddr*)&address, sizeof(address)) < 0) {
        perror("Bind failed");
        exit(1);
	}
 
    // Listen for client connection
    listen(server_fd, 3);
    printf("  Server listening on port %d...\n", PORT);
 
    // Accept connection
    new_socket = accept(server_fd, (struct sockaddr*)&address, (socklen_t*)&addrlen);
    if (new_socket < 0) {
        perror("Accept failed");
        exit(1);
	}
    printf(" Client connected!\n");
 
    // Receive employee details
    recv(new_socket, &basic, sizeof(float), 0);
    recv(new_socket, &hra, sizeof(float), 0);
    recv(new_socket, &da, sizeof(float), 0);
    recv(new_socket, &pt, sizeof(float), 0);
    recv(new_socket, &epf, sizeof(float), 0);
 
    // Calculate Net Salary
    netsalary = basic + hra + da - pt - epf;
 
    // Send result back to client
    send(new_socket, &netsalary, sizeof(float), 0);
    printf(" Net Salary Calculated and Sent: %.2f\n", netsalary);
 
    close(new_socket);
    close(server_fd);
    return 0;
}
 CLIENT:
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
 
int main() {
    int sock;
    struct sockaddr_in serv_addr;
    float basic, hra, da, pt, epf, netsalary;
 
    // Create socket
    sock = socket(AF_INET, SOCK_STREAM, 0);
    if (sock < 0) {
        perror("Socket creation failed");
        exit(1);
	}
 
    serv_addr.sin_family = AF_INET;
    serv_addr.sin_port = htons(PORT);
    serv_addr.sin_addr.s_addr = inet_addr("127.0.0.1"); 
 
    // Connect to server
    if (connect(sock, (struct sockaddr*)&serv_addr, sizeof(serv_addr)) < 0) {
        perror("Connection failed");
        exit(1);
	}
 
    // Get user input
    printf("Enter Basic Pay: ");
    scanf("%f", &basic);
    printf("Enter HRA: ");
    scanf("%f", &hra);
    printf("Enter DA: ");
    scanf("%f", &da);
    printf("Enter PT: ");
    scanf("%f", &pt);
    printf("Enter EPF: ");
    scanf("%f", &epf);
 
    // Send details to server
    send(sock, &basic, sizeof(float), 0);
    send(sock, &hra, sizeof(float), 0);
    send(sock, &da, sizeof(float), 0);
    send(sock, &pt, sizeof(float), 0);
    send(sock, &epf, sizeof(float), 0);
 
    // Receive calculated salary
    recv(sock, &netsalary, sizeof(float), 0);
    printf(" Net Salary Received from Server: %.2f\n", netsalary);
 
    close(sock);
    return 0;
}
2, case of the strings
SERVER:
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <ctype.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int server_fd, new_socket;
    struct sockaddr_in address;
    char buffer[MAX];
    int addrlen = sizeof(address);
 
	
    server_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (server_fd < 0) {
        perror("Socket creation failed");
        exit(1);
	}
 
	
    address.sin_family = AF_INET;
    address.sin_addr.s_addr = INADDR_ANY;
    address.sin_port = htons(PORT);
 
    if (bind(server_fd, (struct sockaddr*)&address, sizeof(address)) < 0) {
        perror("Bind failed");
        exit(1);
	}
 
	
    listen(server_fd, 3);
    printf("  Case Server listening on port %d...\n", PORT);
 
	
    new_socket = accept(server_fd, (struct sockaddr*)&address, (socklen_t*)&addrlen);
    if (new_socket < 0) {
        perror("Accept failed");
        exit(1);
	}
 
    printf(" Client connected!\n");
 
	
    while (1) {
        bzero(buffer, MAX);
        recv(new_socket, buffer, sizeof(buffer), 0);
 
       
        if (strncmp(buffer, "exit", 4) == 0) {
            printf(" Client disconnected.\n");
            break;
        }
 
        printf(" Received: %s", buffer);
 
       
        for (int i = 0; buffer[i] != '\0'; i++) {
            if (islower(buffer[i]))
            	buffer[i] = toupper(buffer[i]);
            else if (isupper(buffer[i]))
            	buffer[i] = tolower(buffer[i]);
        }
 
        printf(" Sending back: %s", buffer);
        send(new_socket, buffer, strlen(buffer), 0);
	}
 
    close(new_socket);
    close(server_fd);
    return 0;
}

CLIENT:
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int sock;
    struct sockaddr_in serv_addr;
    char buffer[MAX];
 
	
    sock = socket(AF_INET, SOCK_STREAM, 0);
    if (sock < 0) {
        perror("Socket creation failed");
        exit(1);
	}
 
    serv_addr.sin_family = AF_INET;
    serv_addr.sin_port = htons(PORT);
    serv_addr.sin_addr.s_addr = inet_addr("127.0.0.1");
 
	
    if (connect(sock, (struct sockaddr*)&serv_addr, sizeof(serv_addr)) < 0) {
        perror("Connection failed");
        exit(1);
	}
 
    printf(" Connected to Case Server\n");
 
	
    while (1) {
        printf("\nEnter string (or 'exit' to quit): ");
        bzero(buffer, MAX);
        fgets(buffer, MAX, stdin);
 
        send(sock, buffer, strlen(buffer), 0);
 
        if (strncmp(buffer, "exit", 4) == 0)
            break;
 
        bzero(buffer, MAX);
        recv(sock, buffer, sizeof(buffer), 0);
 
        printf(" Converted string: %s", buffer);
	}
 
    close(sock);
    return 0;
}
3, Write a program for UDP Client-Server Chat
SERVER:
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int sockfd;
    char buffer[MAX];
    struct sockaddr_in server_addr, client_addr;
    socklen_t addr_len = sizeof(client_addr);
 
	
    sockfd = socket(AF_INET, SOCK_DGRAM, 0);
    if (sockfd < 0) {
        perror("Socket creation failed");
        exit(1);
	}
 
	
    server_addr.sin_family = AF_INET;
    server_addr.sin_addr.s_addr = INADDR_ANY;
    server_addr.sin_port = htons(PORT);
 
	
    if (bind(sockfd, (struct sockaddr*)&server_addr, sizeof(server_addr)) < 0) {
        perror("Bind failed");
        exit(1);
	}
 
    printf(" UDP Server listening on port %d...\n", PORT);
 
    while (1) {
        bzero(buffer, MAX);
        recvfrom(sockfd, buffer, MAX, 0, (struct sockaddr*)&client_addr, &addr_len);
 
       
        if (strncmp(buffer, "exit", 4) == 0) {
            printf(" Client disconnected.\n");
            break;
        }
 
        printf("Client: %s", buffer);
 
        bzero(buffer, MAX);
        printf("Server: ");
        fgets(buffer, MAX, stdin);
 
        sendto(sockfd, buffer, strlen(buffer), 0, (struct sockaddr*)&client_addr, addr_len);
	}
 
    close(sockfd);
    return 0;
}
CLIENT:
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int sockfd;
    char buffer[MAX];
    struct sockaddr_in server_addr;
    socklen_t addr_len = sizeof(server_addr);
 
	
    sockfd = socket(AF_INET, SOCK_DGRAM, 0);
    if (sockfd < 0) {
        perror("Socket creation failed");
        exit(1);
	}
 
  
    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(PORT);
    server_addr.sin_addr.s_addr = inet_addr("127.0.0.1");
 
    printf(" UDP Chat Client Started\n");
 
    while (1) {
        printf("Client: ");
        bzero(buffer, MAX);
        fgets(buffer, MAX, stdin);
 
        sendto(sockfd, buffer, strlen(buffer), 0, (struct sockaddr*)&server_addr, addr_len);
 
        if (strncmp(buffer, "exit", 4) == 0)
            break;
 
        bzero(buffer, MAX);
        recvfrom(sockfd, buffer, MAX, 0, (struct sockaddr*)&server_addr, &addr_len);
        printf("Server: %s", buffer);
	}
 
    close(sockfd);
    return 0;
}
3, Implement C program to simulate of sliding window protocol.
Onecodeslide.c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <unistd.h> // for sleep()
 
#define TOTAL_FRAMES 10
#define WINDOW_SIZE 4
 
 
void send_frame(int frame) {
    printf(" Sending frame %d\n", frame);
}
 
int receive_ack(int frame) {
    // Randomly decide if ACK is lost or received
    int ack = rand() % 2; // 0 = lost, 1 = received
    if (ack)
        printf(" ACK received for frame %d\n", frame);
    else
        printf(" ACK lost for frame %d\n", frame);
    return ack;
}
 
int main() {
    int sent = 0;
    srand(time(NULL));
 
    printf("=== SLIDING WINDOW PROTOCOL SIMULATION ===\n");
    printf("Total Frames: %d | Window Size: %d\n\n", TOTAL_FRAMES, WINDOW_SIZE);
 
    while (sent < TOTAL_FRAMES) {
        int i;
 
 
        for (i = sent; i < sent + WINDOW_SIZE && i < TOTAL_FRAMES; i++)
            send_frame(i + 1);
 
 
        sleep(1);
 
       
        for (i = sent; i < sent + WINDOW_SIZE && i < TOTAL_FRAMES; i++) {
            if (receive_ack(i + 1))
            	sent++;
            else {
            	printf(" Retransmitting from frame %d...\n\n", i + 1);
            	break;
            }
        }
 
        printf("-----------------------------\n");
	}
 
    printf(" All frames sent and acknowledged successfully!\n");
    return 0;
}
4, Write a program to implement inter process communication (chat) using datagram sockets with the help of socket interfaces UDP sockets.
SERVER:
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int sockfd;
    char buffer[MAX];
    struct sockaddr_in server_addr, client_addr;
    socklen_t addr_len = sizeof(client_addr);
 
	
    sockfd = socket(AF_INET, SOCK_DGRAM, 0);
    if (sockfd < 0) {
        perror("Socket creation failed");
        exit(1);
	}
 
    server_addr.sin_family = AF_INET;
    server_addr.sin_addr.s_addr = INADDR_ANY;
    server_addr.sin_port = htons(PORT);
 
    if (bind(sockfd, (struct sockaddr*)&server_addr, sizeof(server_addr)) < 0) {
        perror("Bind failed");
        exit(1);
	}
 
    printf(" UDP Server started on port %d...\n", PORT);
 
    while (1) {
        bzero(buffer, MAX);
        recvfrom(sockfd, buffer, MAX, 0, (struct sockaddr*)&client_addr, &addr_len);
 
        if (strncmp(buffer, "exit", 4) == 0) {
            printf(" Client disconnected.\n");
            break;
        }
        printf("Client: %s", buffer);
        bzero(buffer, MAX);
        printf("Server: ");
        fgets(buffer, MAX, stdin);
        sendto(sockfd, buffer, strlen(buffer), 0, (struct sockaddr*)&client_addr, addr_len);
	}
    close(sockfd);
    return 0;
}
CLIENT:
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int sockfd;
    char buffer[MAX];
    struct sockaddr_in server_addr;
    socklen_t addr_len = sizeof(server_addr);
 
    sockfd = socket(AF_INET, SOCK_DGRAM, 0);
    if (sockfd < 0) {
        perror("Socket creation failed");
        exit(1);
	}
 
    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(PORT);
    server_addr.sin_addr.s_addr = inet_addr("127.0.0.1");  // localhost
 
    printf(" UDP Client started...\n");
 
    while (1) {
        printf("Client: ");
        bzero(buffer, MAX);
        fgets(buffer, MAX, stdin);
 
        sendto(sockfd, buffer, strlen(buffer), 0, (struct sockaddr*)&server_addr, addr_len);
 
        if (strncmp(buffer, "exit", 4) == 0)
            break;
 
        bzero(buffer, MAX);
        recvfrom(sockfd, buffer, MAX, 0, (struct sockaddr*)&server_addr, &addr_len);
        printf("Server: %s", buffer);
	}
 
    close(sockfd);
    return 0;
}
5. Write a program to implement CRC error detection technique.
CRC.C
#include <stdio.h>
#include <string.h>
 
#define MAX 100
 
void xorOperation(char *dividend, char *divisor, int pos) {
    for (int i = 0; i < strlen(divisor); i++) {
        dividend[pos + i] = (dividend[pos + i] == divisor[i]) ? '0' : '1';
	}
}
 
void divide(char *dividend, char *divisor) {
    int div_len = strlen(divisor);
    int total_len = strlen(dividend);
 
    for (int i = 0; i <= total_len - div_len; i++) {
        if (dividend[i] == '1') {
            xorOperation(dividend, divisor, i);
        }
	}
}
 
int main() {
    char data[MAX], divisor[MAX], dividend[MAX], remainder[MAX];
	
    printf("Enter Data: ");
    scanf("%s", data);
    printf("Enter Generator (Divisor): ");
    scanf("%s", divisor);
 
    int data_len = strlen(data);
    int div_len = strlen(divisor);
    int total_len = data_len + div_len - 1;
 
    strcpy(dividend, data);
 
    for (int i = 0; i < div_len - 1; i++)
        strcat(dividend, "0");
 
    printf("\nDividend (Data + Zeros): %s\n", dividend);
 
    char temp[MAX];
    strcpy(temp, dividend);
    divide(temp, divisor);
 
    strcpy(remainder, temp + data_len);
    printf("Remainder: %s\n", remainder);
 
    strcat(data, remainder);
    printf("Transmitted Frame: %s\n", data);
 
    printf("\nAt Receiver Side:\n");
    char received[MAX];
    printf("Enter Received Frame: ");
    scanf("%s", received);
 
    divide(received, divisor);
 
    int error = 0;
    for (int i = strlen(received) - (div_len - 1); i < strlen(received); i++) {
        if (received[i] != '0') {
            error = 1;
            break;
        }
	}
    if (error)
        printf(" Error detected in received data!\n");
    else
        printf(" No error detected. Data received correctly.\n");
 
    return 0;
}
6, Write a program to implement a client-server service (internet domain, stream socket) which does the following.
Server Code — tcp_server.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <ctype.h>
 
#define MAX 1024
 
void str_to_upper(char *str) {
    for (int i = 0; str[i]; i++)
        str[i] = toupper(str[i]);
}
 
int main(int argc, char *argv[]) {
    if (argc != 2) {
        printf("Usage: %s <PORT>\n", argv[0]);
        return -1;
	}
 
    int PORT = atoi(argv[1]);
    int server_fd, new_socket;
    struct sockaddr_in server_addr, client_addr;
    char buffer[MAX];
    socklen_t addrlen = sizeof(client_addr);
 
    // 1. Create socket
    server_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (server_fd < 0) {
        perror("Socket failed");
        exit(1);
	}
 
    // 2. Configure address
    server_addr.sin_family = AF_INET;
    server_addr.sin_addr.s_addr = INADDR_ANY;
    server_addr.sin_port = htons(PORT);
 
    // 3. Bind
    if (bind(server_fd, (struct sockaddr *)&server_addr, sizeof(server_addr)) < 0) {
        perror("Bind failed");
        exit(1);
	}
 
    // 4. Listen
    listen(server_fd, 3);
    printf("Server listening on port %d...\n", PORT);
 
    // 5. Accept client
    new_socket = accept(server_fd, (struct sockaddr *)&client_addr, &addrlen);
    printf(" Client connected.\n");
 
    // 6. Chat loop
    while (1) {
        bzero(buffer, MAX);
        recv(new_socket, buffer, sizeof(buffer), 0);
        printf("Client: %s", buffer);
 
        if (strncmp(buffer, "Bye", 3) == 0 || strncmp(buffer, "bye", 3) == 0) {
            strcpy(buffer, "Bye");
            send(new_socket, buffer, strlen(buffer), 0);
            printf("Closing connection...\n");
            break;
        }
 
        str_to_upper(buffer);
        send(new_socket, buffer, strlen(buffer), 0);
	}
 
    close(new_socket);
    close(server_fd);
    return 0;
}
Client Code — tcp_client.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define MAX 1024
 
int main(int argc, char *argv[]) {
    if (argc != 3) {
        printf("Usage: %s <SERVER_IP> <PORT>\n", argv[0]);
        return -1;
	}
 
    char *SERVER_IP = argv[1];
    int PORT = atoi(argv[2]);
    int sockfd;
    struct sockaddr_in server_addr;
    char buffer[MAX];
 
    sockfd = socket(AF_INET, SOCK_STREAM, 0);
    if (sockfd < 0) {
        perror("Socket failed");
        exit(1);
	}
 
    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(PORT);
    server_addr.sin_addr.s_addr = inet_addr(SERVER_IP);
 
    if (connect(sockfd, (struct sockaddr *)&server_addr, sizeof(server_addr)) < 0) {
        perror("Connection failed");
        exit(1);
	}
 
    printf(" Connected to server %s:%d\n", SERVER_IP, PORT);
 
    // 4. Chat loop
    while (1) {
        printf("Client: ");
        bzero(buffer, MAX);
        fgets(buffer, MAX, stdin);
 
        send(sockfd, buffer, strlen(buffer), 0);
 
        if (strncmp(buffer, "Bye", 3) == 0 || strncmp(buffer, "bye", 3) == 0)
            break;
 
        bzero(buffer, MAX);
        recv(sockfd, buffer, sizeof(buffer), 0);
        printf("Server: %s\n", buffer);
	}
 
    close(sockfd);
    return 0;
}
Server Code — atm_server.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
struct Customer {
    char name[50];
    int card_no;
    int pin;
    float balance;
};
 
int main() {
    struct Customer db[] = {
        {"SARO", 1234, 1111, 10000.0},
        {"RAJ",  5678, 2222, 5000.0},
        {"ANU",  9876, 3333, 7500.0}
    };
    int db_size = 3;
 
    int server_fd, new_socket;
    struct sockaddr_in address;
    socklen_t addrlen = sizeof(address);
 
    server_fd = socket(AF_INET, SOCK_STREAM, 0);
    address.sin_family = AF_INET;
    address.sin_addr.s_addr = INADDR_ANY;
    address.sin_port = htons(8080);
 
    bind(server_fd, (struct sockaddr *)&address, sizeof(address));
    listen(server_fd, 3);
    printf(" ATM Server ready on port 8080...\n");
 
    new_socket = accept(server_fd, (struct sockaddr *)&address, &addrlen);
    printf("Client connected!\n");
 
    int card, pin;
    read(new_socket, &card, sizeof(card));
    read(new_socket, &pin, sizeof(pin));
 
    int found = 0, index = -1;
    for (int i = 0; i < db_size; i++) {
        if (db[i].card_no == card && db[i].pin == pin) {
            found = 1;
            index = i;
            break;
        }
	}
 
    if (!found) {
        char msg[] = "Invalid Card or PIN!";
        write(new_socket, msg, sizeof(msg));
        close(new_socket);
        return 0;
	}
 
    char msg[100];
    sprintf(msg, "Welcome %s! Your Balance: ₹%.2f", db[index].name, db[index].balance);
    write(new_socket, msg, sizeof(msg));
 
    float withdraw;
    read(new_socket, &withdraw, sizeof(withdraw));
 
    if (withdraw > db[index].balance) {
        char warn[] = " Insufficient Balance!";
        write(new_socket, warn, sizeof(warn));
	} else {
        db[index].balance -= withdraw;
        char ok[100];
        sprintf(ok, " Withdraw Successful! New Balance: ₹%.2f", db[index].balance);
        write(new_socket, ok, sizeof(ok));
	}
 
    close(new_socket);
    close(server_fd);
    return 0;
}
Client Code — atm_client.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
int main() {
    int sockfd;
    struct sockaddr_in server_addr;
    sockfd = socket(AF_INET, SOCK_STREAM, 0);
 
    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(8080);
    server_addr.sin_addr.s_addr = inet_addr("127.0.0.1");
 
    connect(sockfd, (struct sockaddr *)&server_addr, sizeof(server_addr));
 
    int card, pin;
    float withdraw;
    char buffer[1024];
 
    printf("Enter Card Number: ");
    scanf("%d", &card);
    printf("Enter PIN: ");
    scanf("%d", &pin);
 
    write(sockfd, &card, sizeof(card));
    write(sockfd, &pin, sizeof(pin));
 
    read(sockfd, buffer, sizeof(buffer));
    printf("%s\n", buffer);
 
    if (strncmp(buffer, "Invalid", 7) == 0) {
        close(sockfd);
        return 0;
	}
 
    printf("Enter Amount to Withdraw: ");
    scanf("%f", &withdraw);
 
    write(sockfd, &withdraw, sizeof(withdraw));
    bzero(buffer, sizeof(buffer));
    read(sockfd, buffer, sizeof(buffer));
    printf("%s\n", buffer);
 
    close(sockfd);
    return 0;
}
7, Implement a program for connection-oriented Service in which server reverses the string sent by the client and sends it back.
SERVER:
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
void reverseString(char *str) {
    int len = strlen(str);
    int i, j;
    char temp;
    for (i = 0, j = len - 2; i < j; i++, j--) {
        temp = str[i];
        str[i] = str[j];
        str[j] = temp;
	}
}
 
int main() {
    int server_fd, new_socket;
    struct sockaddr_in address;
    char buffer[MAX];
    socklen_t addrlen = sizeof(address);
 
    server_fd = socket(AF_INET, SOCK_STREAM, 0);
    address.sin_family = AF_INET;
    address.sin_addr.s_addr = INADDR_ANY;
    address.sin_port = htons(PORT);
 
    bind(server_fd, (struct sockaddr*)&address, sizeof(address));
    listen(server_fd, 3);
    printf("Server is waiting for connection...\n");
 
    new_socket = accept(server_fd, (struct sockaddr*)&address, &addrlen);
    printf("Client connected!\n");
 
    while (1) {
        bzero(buffer, MAX);
        recv(new_socket, buffer, sizeof(buffer), 0);
 
        if (strncmp(buffer, "exit", 4) == 0) {
            printf("Client disconnected.\n");
            break;
        }
 
        printf("Received: %s", buffer);
        reverseString(buffer);
        send(new_socket, buffer, strlen(buffer), 0);
	}
 
    close(new_socket);
    close(server_fd);
    return 0;
}
CLIENT:
#include <stdio.h>
#include <string.h>
#include <stdlib.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int sockfd;
    struct sockaddr_in server_addr;
    char buffer[MAX];
 
    sockfd = socket(AF_INET, SOCK_STREAM, 0);
    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(PORT);
    server_addr.sin_addr.s_addr = inet_addr("127.0.0.1");
 
    connect(sockfd, (struct sockaddr*)&server_addr, sizeof(server_addr));
    printf("Connected to server.\n");
 
    while (1) {
        printf("Enter string (type 'exit' to quit): ");
        bzero(buffer, MAX);
        fgets(buffer, MAX, stdin);
 
        send(sockfd, buffer, strlen(buffer), 0);
 
        if (strncmp(buffer, "exit", 4) == 0)
            break;
 
        bzero(buffer, MAX);
        recv(sockfd, buffer, sizeof(buffer), 0);
        printf("Reversed from Server: %s\n", buffer);
	}
 
    close(sockfd);
    return 0;
}
8, Write a program to implement inter process communication (chat) using stream sockets with the help of socket interfaces provided TCP sockets.
tcp_chat_server.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int server_fd, new_socket;
    struct sockaddr_in address;
    char buffer[MAX];
    socklen_t addrlen = sizeof(address);
 
  
    server_fd = socket(AF_INET, SOCK_STREAM, 0);
    if (server_fd == -1) {
        perror("Socket creation failed");
        exit(1);
	}
 
    
    address.sin_family = AF_INET;
    address.sin_addr.s_addr = INADDR_ANY;
    address.sin_port = htons(PORT);
 

    if (bind(server_fd, (struct sockaddr *)&address, sizeof(address)) < 0) {
        perror("Bind failed");
        exit(1);
	}
 
 
    listen(server_fd, 3);
    printf(" Server listening on port %d...\n", PORT);
 

    new_socket = accept(server_fd, (struct sockaddr *)&address, &addrlen);
    printf(" Client connected!\n\n");
 
    while (1) {
        bzero(buffer, MAX);
        recv(new_socket, buffer, sizeof(buffer), 0);
        printf("Client: %s", buffer);
 
        if (strncmp(buffer, "exit", 4) == 0) {
            printf("Client exited chat.\n");
            break;
        }
 
        bzero(buffer, MAX);
        printf("Server: ");
        fgets(buffer, MAX, stdin);
        send(new_socket, buffer, strlen(buffer), 0);
 
        if (strncmp(buffer, "exit", 4) == 0)
            break;
	}
 
    close(new_socket);
    close(server_fd);
    return 0;
}
 Client Program – tcp_chat_client.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int sockfd;
    struct sockaddr_in server_addr;
    char buffer[MAX];
 
  
    sockfd = socket(AF_INET, SOCK_STREAM, 0);
    if (sockfd == -1) {
        perror("Socket creation failed");
        exit(1);
	}
 

    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(PORT);
    server_addr.sin_addr.s_addr = inet_addr("127.0.0.1");
 
    
    if (connect(sockfd, (struct sockaddr *)&server_addr, sizeof(server_addr)) < 0) {
        perror("Connection failed");
        exit(1);
	}
 
    printf(" Connected to Server.\n\n");
 
    while (1) {
        bzero(buffer, MAX);
        printf("Client: ");
        fgets(buffer, MAX, stdin);
        send(sockfd, buffer, strlen(buffer), 0);
 
        if (strncmp(buffer, "exit", 4) == 0)
            break;
 
        bzero(buffer, MAX);
        recv(sockfd, buffer, sizeof(buffer), 0);
        printf("Server: %s", buffer);
 
        if (strncmp(buffer, "exit", 4) == 0)
            break;
	}
 
    close(sockfd);
    return 0;
}
9, Write a program to implement DNS client server using UDP sockets.
Server Program – dns_server.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
#include <netdb.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int sockfd;
    struct sockaddr_in server_addr, client_addr;
    char buffer[MAX];
    socklen_t len = sizeof(client_addr);
 
    // Create UDP socket
    sockfd = socket(AF_INET, SOCK_DGRAM, 0);
    if (sockfd < 0) {
        printf("Socket creation failed.\n");
        exit(1);
	}
 
    // Configure server details
    server_addr.sin_family = AF_INET;
    server_addr.sin_addr.s_addr = INADDR_ANY;
    server_addr.sin_port = htons(PORT);
 
    // Bind the socket with the server address
    if (bind(sockfd, (struct sockaddr*)&server_addr, sizeof(server_addr)) < 0) {
        printf("Bind failed.\n");
        exit(1);
	}
 
    printf("DNS Server is running on port %d...\n", PORT);
 
    while (1) {
        bzero(buffer, MAX);
        recvfrom(sockfd, buffer, sizeof(buffer), 0, (struct sockaddr*)&client_addr, &len);
        printf("Client requested domain: %s\n", buffer);
 
        // Remove newline if any
        buffer[strcspn(buffer, "\n")] = 0;
 
        // DNS lookup
        struct hostent *host = gethostbyname(buffer);
        char *ip;
 
        if (host == NULL) {
            ip = "Invalid domain name";
        } else {
            ip = inet_ntoa(*(struct in_addr*)host->h_addr);
        }
 
        sendto(sockfd, ip, strlen(ip), 0, (struct sockaddr*)&client_addr, len);
        printf("Sent IP address: %s\n\n", ip);
	}
 
    close(sockfd);
    return 0;
}
Client Program – dns_client.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>
 
#define PORT 8080
#define MAX 1024
 
int main() {
    int sockfd;
    struct sockaddr_in server_addr;
    char buffer[MAX];
    char domain[MAX];
    socklen_t len = sizeof(server_addr);
 
    // Create UDP socket
    sockfd = socket(AF_INET, SOCK_DGRAM, 0);
    if (sockfd < 0) {
        printf("Socket creation failed.\n");
        exit(1);
	}
 
    // Configure server details
    server_addr.sin_family = AF_INET;
    server_addr.sin_port = htons(PORT);
    server_addr.sin_addr.s_addr = inet_addr("127.0.0.1");
 
    printf("DNS Client started.\n");
 
    while (1) {
        printf("\nEnter domain name (or type 'exit' to quit): ");
        fgets(domain, MAX, stdin);
 
        if (strncmp(domain, "exit", 4) == 0)
            break;
 
        sendto(sockfd, domain, strlen(domain), 0, (struct sockaddr*)&server_addr, len);
 
        bzero(buffer, MAX);
        recvfrom(sockfd, buffer, sizeof(buffer), 0, (struct sockaddr*)&server_addr, &len);
 
        printf("IP Address: %s\n", buffer);
	}
 
    close(sockfd);
    return 0;
}
 
 
 
 
 
 
 
 
 

