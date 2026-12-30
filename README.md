# ipstore

A fast and simple key-value store using `netip.Addr` and `netip.Prefix` as keys.

## Description

The `ipstore` package provides a fast and simple in-memory key-value storage for network addresses.
You can store Go `any` types indexed by `netip.Addr` and `netip.Prefix` keys.
The storage is generically typed at time of instantiation, meaning that type safety is provided through Go's generics support.

The heavy lifting is done by the awesome [bart](https://github.com/gaissmai/bart) package, which provides a (compact) multibit-trie to efficiently index IP addresses and CIDR ranges.

## Usage

```bash
go get "github.com/hslatman/ipstore"
```

```go
package main

import (
    "fmt"
    "net/netip"
    
    "github.com/hslatman/ipstore"
)

func main() {
    // create new instance taking strings as values
    store := ipstore.New[string]()
    ip := netip.ParseAddr("127.0.0.1")
    
    // add `value` to the store indexed by IP; can result in error
    _ := store.Add(ip, "value")

    // returns the number of entries in the store
    _ := store.Len()

    // returns true
    t, _ := store.Contains(ip)

    // returns all entries (CIDR ranges) matching the IP
    r, err := store.Get(ip)
    for _, e := range r {
        fmt.Println(e)
    }

    // deletes the entry from the store
    _ := store.Remove(ip)
}
```

## Benchmarks

```bash
$ go test -run=XXX -benchmem -bench=. ./...
goos: darwin
goarch: arm64
pkg: github.com/hslatman/ipstore
cpu: Apple M1 Max
BenchmarkInsertions24Bits-10    	   44379	     27306 ns/op	   18032 B/op	     528 allocs/op
BenchmarkInsertions16Bits-10    	     146	   7996254 ns/op	 4610554 B/op	  134353 allocs/op
BenchmarkRetrievals24Bits-10    	   60458	     20715 ns/op	   20480 B/op	     256 allocs/op
BenchmarkRetrievals16Bits-10    	     195	   6052158 ns/op	 5312891 B/op	   66558 allocs/op
BenchmarkDeletes24Bits-10       	   19648	     61009 ns/op	   18081 B/op	     529 allocs/op
BenchmarkDeletes16Bits-10       	      69	  17195512 ns/op	 4692461 B/op	  135111 allocs/op
BenchmarkMixed24Bits-10         	    5848	    201137 ns/op	   59174 B/op	    1044 allocs/op
BenchmarkMixed16Bits-10         	      19	  57041434 ns/op	15992350 B/op	  271882 allocs/op
BenchmarkAll24Bits-10           	  270914	      4729 ns/op	   13568 B/op	       1 allocs/op
BenchmarkAll16Bits-10           	    1018	   1138158 ns/op	 3145728 B/op	       1 allocs/op
PASS
ok  	github.com/hslatman/ipstore	16.469s
```

## [cidranger](https://github.com/yl2chen/cidranger) vs. [bart](https://github.com/gaissmai/bart)

This repository used to use a fork of [github.com/yl2chen/cidranger](https://github.com/yl2chen/cidranger).
We've switched to [github.com/gaissmai/bart](https://github.com/gaissmai/bart) for better overall performance, and it contains all the functionality needed exposed in `ipstore`.

## TODO

* Improve README
* Add (more) tests
* Add additional (utility) functions?
* Add function for retrieving the first match? I.e. the first `any` in the slice that matches.
