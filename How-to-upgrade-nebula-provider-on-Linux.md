1. Download the correct version from github ("https://github.com/samoslab/nebula/releases/tag/nebula-provider-1.0":https://github.com/samoslab/nebula/releases/tag/nebula-provider-1.0) , for example, if you are amd64 linux:

<pre><code>wget https://github.com/samoslab/nebula/releases/download/nebula-provider-1.0/nebula-provider-1.0.0-linux-amd64.tar.bz2
wget https://github.com/samoslab/nebula/releases/download/nebula-provider-1.0/nebula-provider-1.0.0-linux-arm64.tar.bz2-sha256sum.txt</code></pre>

2. Exatract the file:

<pre><code>tar xvjf nebula-provider-1.0.0-linux-amd64.tar.bz2</code></pre>

3. Delete useless files:

<pre><code>rm nebula-provider-1.0.0-linux-amd64.tar.bz2
rm nebula-provider-1.0.0-linux-arm64.tar.bz2-sha256sum.txt</code></pre>

4. Stop old process:

<pre><code>pkill nebula-provider</code></pre>

5. Start the new nebula-provider:

<pre><code>nohup ./nebula-provider daemon &</code></pre>

6. Check if you are online on storage.samos.io
