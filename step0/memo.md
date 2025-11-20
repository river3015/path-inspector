# Go のインストール
`mise use -g go@latest`
```
❯ mise list
Tool  Version  Source                      Requested
go    1.25.4   ~/.config/mise/config.toml  latest
```

```
❯ go version
go version go1.25.4 darwin/arm64
```

```
❯ go mod init
go: cannot determine module path for source directory /Users/aikawamasahiro/git/path-inspector (outside GOPATH, module path must be specified)

Example usage:
        'go mod init example.com/m' to initialize a v0 or v1 module
        'go mod init example.com/m/v2' to initialize a v2 module

Run 'go help mod init' for more information.
```


どこからモジュールをimportするかの設定
```
❯ go mod init github.com/river3015/path-inspector
go: creating new go.mod: module github.com/river3015/path-inspector
go: to add module requirements and sums:
        go mod tidy
```

hello.goの作成

実行
`go run hello.go`

ビルド
```
go build hello.go
./hello
```
