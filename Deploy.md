
```mermaid
  graph LR;
      a[analyze] --> c[code];
      build -- failed --> a
      c --> pr[pull request]
      %%pr --> cr
      cr{review} -- needs improvement --> a
      pr --> build{build}
      build -- success --> cr
      cr -- lgtm --> d1[deploy test]
      d1 --> t1{test}
      t1 -- problems identified --> a
      t1 -- pass --> d2[deploy production]
      
```