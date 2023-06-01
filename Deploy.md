
```mermaid
  graph BT;
      a[analyze] --> c[code];
      build -- failed --> a
      c --> pr[pull request]
      %%pr --> cr
      cr{review} -- needs improvement --> a
      pr --> build{build}
      build -- success --> cr
      cr -- lgtm --> d1[deploy test]
      d1 --> t1{validate<br/>and<br />verify}
      t1 -- improvements identified --> a
      t1 -- pass --> d2[deploy production]
      
```