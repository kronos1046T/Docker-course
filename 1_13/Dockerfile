FROM golang:1.24
WORKDIR /myproject


COPY . .
RUN go build -o server
EXPOSE 8080
CMD ["./server"]