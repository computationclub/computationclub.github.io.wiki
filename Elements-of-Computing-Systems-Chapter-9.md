![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-05-05/group.jpg)

# Preamble

We began by finishing the VM translator from [[the previous meeting|Elements of Computing Systems Chapter 8]]:

* [Implement `CodeWriter#write_init` and call it from `bin/translator`](https://github.com/computationclub/vm-translator/commit/646dd55751d9fdb30de8f44c4839e34b300a3129): enabling us to conditionally generate the necessary initialisation code;
* [Generate assembly that uses independent labels for files and functions](https://github.com/computationclub/vm-translator/commit/1c2fdf6598bb3ce890a244c94b2351b13b653344): to support labels across multiple files and functions;
* [Support multiple files in the translator](https://github.com/computationclub/vm-translator/commit/01ac91cd035a66331bbda0624bc0a3080910e6d2): now using the filename to scope labels.

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-05-05/leo.jpg)

As Chapter 9's project is to write any program of our choice in Jack, we instead chose to spend the rest of the meeting attempting to refactor the rather gnarly assembly-generating code we'd written previously:

* [Refactor: introduce an `AssemblyWriter` and extract common operations](https://github.com/computationclub/vm-translator/commit/504fa1a68d713131e6c6ce1bc4a484bf768d8c57);
* [Extract `AssemblyWriter#pop_register_d` and `#jump_to`](https://github.com/computationclub/vm-translator/commit/f47e4c2560ede1ce8feea1aa5fbaa4e1a3431bd8);
* [Extract `AssemblyWriter#define_label`](https://github.com/computationclub/vm-translator/commit/3a378bc6b9e042e063eea9f3b0f2178b3df49d12);
* [Extract `AssemblyWriter#push_value` and `#push_value_at`](https://github.com/computationclub/vm-translator/commit/781759258220992f75e2951f94776e42bc96f23a);
* [Extract `AssemblyWriter#copy`](https://github.com/computationclub/vm-translator/commit/2bf09fcd5044caa0ae2b010b71af43b1387c9596);
* [Use `AssemblyWriter#push_value` in `CodeWriter#write_push`](https://github.com/computationclub/vm-translator/commit/f47a1c377fc07f5f18ca8214c75e0f96058a56b9).

![](https://github.com/computationclub/computationclub.github.io/wiki/images/2015-05-05/failure.jpg)

## Thanks

Thanks to Leo for typing once again and to Geckoboard for hosting. Thanks again to Tom for his work on the `vm-translator` test suite which was invaluable during the exercises.