# HackerDNA – Path Traversal Challenge Write-up

**Lab Link:** https://hackerdna.com/labs/path-traversal

## 1. Introduction

The objective of this challenge was to identify and exploit a Path Traversal vulnerability in a vulnerable file server. The lab used Apache HTTP Server 2.4.49 and simulated the vulnerability associated with CVE-2021-41773.

## 2. Initial Reconnaissance

First, I accessed the target website and inspected its HTTP response.

- **Target IP:** `34.240.38.160`
- **Web Server:** Apache/2.4.49 (Unix)
- **Challenge Name:** File Server – Path Traversal Challenge

The homepage provided two endpoints:

- `/vulnerable.cgi`
- `/test.cgi`

## 3. Identifying the Vulnerable Endpoint

I accessed `/vulnerable.cgi` and inspected the response. The page provided the following usage format:

```text
?vfile=filename
```

The actual parameter was `file`, which allowed users to request files from the server. I identified it as the main input for testing path traversal.

## 4. Testing the Vulnerability

I used directory traversal sequences to access a file outside the web root.

**Command:**

```bash
curl -i 'http://34.240.38.160/vulnerable.cgi?file=../../../../etc/passwd'
```

The server returned the requested file contents successfully. This confirmed that the application allowed access to files outside its intended directory.

The response also revealed the web root directory:

```text
/usr/local/apache2/htdocs/
```

## 5. Result

The Path Traversal vulnerability was successfully identified and demonstrated. By manipulating the `file` parameter with directory traversal sequences, I accessed files outside the application's web root.

## 6. Conclusion

This lab demonstrated how improper file path validation can expose sensitive server files. It highlighted the importance of validating user input, restricting file access to approved directories, and keeping web server software updated. Note that the writeup is only for educational purposes along with other writeups on the prfile.
