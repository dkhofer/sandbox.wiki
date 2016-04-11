Today I saw a post describing a "count all paths" problem and solutions to it written in Ruby, C, and Go: http://rayhightower.com/blog/2016/04/11/comparing-ruby-c-and-go/

I decided to try a (one-liner) solution in Crystal: https://github.com/dkhofer/sandbox/blob/master/crystal/all_paths.cr

The payoff:

```
$ crystal build crystal/all_paths.cr --release
$ time ./all_paths
184756

real	0m0.017s
user	0m0.009s
sys	    0m0.005s
```

I think this shows, at least for problems of this scale, that the syntax of Go and C is not what makes them superior in performance to Ruby.  It's just that they have compilers.  :-)