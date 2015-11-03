Perf results from comparing Crystal and Ruby:

> Gothics:sandbox hofer$ ruby ruby/perf.rb  
> ruby,fib,1.205366977956146  
> ruby,parse_int,0.7266300090122968  
> ruby,mandel,11.557513003936037  
> ruby,quicksort,5.742206994909793  
> ruby,pi_sum,644.9551960104145  
> ruby,rand_mat_stat,7622.015934000956  
> ruby,rand_mat_mul,39460.20705398405  
> Gothics:sandbox hofer$ crystal crystal/perf.cr --release  
> crystal,fib,0.779  
> crystal,parse_int,0.428  
> crystal,mandel,0.192  
> crystal,quicksort,0.798  
> crystal,pi_sum,0.001  
> crystal,rand_mat_stat,229.292  
> crystal,rand_mat_mul,11315.4  
> Gothics:sandbox hofer$ ruby --version  
> ruby 2.2.1p85 (2015-02-26 revision 49769) [x86_64-darwin14]  
> Gothics:sandbox hofer$ crystal --version  
> Crystal 0.9.1 (Sun Nov  1 18:28:55 UTC 2015)  