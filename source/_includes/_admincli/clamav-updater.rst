
|product| uses ``carbonio-avdb-updater`` to download additional antivirus
signatures for ClamAV.

In |product| 26.12, the updater runs on Quarkus. It serves the signatures
on port ``10000``. On each MTA Node, the ClamAV sidecar connects
directly to ``carbonio-avdb-updater``.

The signatures are available only through the internal service mesh.
You cannot download them from the public Proxy. The Proxy no longer
serves signatures through nginx. It no longer registers
``carbonio-clamav-signature-provider``.

Install the Updater Package
~~~~~~~~~~~~~~~~~~~~~~~~~~~

If the updater is already installed, see :ref:`clamav-upgrade-sigs`.

Install the ``carbonio-avdb-updater`` package on **one Node only** for
the entire |product| installation. This is usually a Proxy Node.
All MTA Nodes use the same updater.

On the selected Node, run the command for your operating system as the |ru|.

.. tab-set::

   .. tab-item:: Ubuntu
      :sync: ubuntu

      .. code:: console

         # apt install carbonio-avdb-updater
 
   .. tab-item:: RHEL
      :sync: rhel

      .. code:: console

         # dnf install carbonio-avdb-updater

To complete the installation, run

.. code:: console

   # pending-setups -a

The command will ask for the password stored in the
:file:`/var/lib/service-discover/password` on the *Directory Leader*
Node (i.e., the node on which the Mesh server is installed).

.. _clamav-upgrade-sigs:

Upgrade Order for |product| 26.12
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Before you upgrade, move any custom settings from
:file:`/opt/zextras/conf/avdb-updater-config.properties` to a
``systemd`` override. See :ref:`clamav-conf-sigs`.

Upgrade the Nodes in this order. After **each step**, run
``pending-setups -a`` as the |ru| on each Node you upgraded in that step.

#. Upgrade the Node that runs ``carbonio-avdb-updater``.
#. Upgrade **every MTA Node** (ClamAV).
#. Upgrade **every Proxy Node**.

Verify Signature Status
~~~~~~~~~~~~~~~~~~~~~~~

In order to verify that the service is working and signatures are
updated, you can check the service's log.

.. code:: console

   # journalctl -u carbonio-avdb-updater.service

If the signatures are updated, you will find in the log a block
similar to::

   Oct 18 09:28:25 srv2.example.com systemd[1]: Started Carbonio anti-virus updater
   ..
   Oct 18 09:28:28 srv2.example.com carbonio-avdb-updater[2628063]: 09:28:28.028 [AVDB Scheduler_Worker-1] INFO  com.zextras.avdb.jobs.AvdbJob - ********************* S T A R T I N G ********************
   Oct 18 09:28:28 srv2.example.com carbonio-avdb-updater[2628063]: 09:28:28.039 [pool-1-thread-1] INFO  c.z.a.client.networking.Downloader - download starting : /md5list.txt
   Oct 18 09:28:28 srv2.example.com carbonio-avdb-updater[2628063]: 09:28:28.343 [pool-1-thread-1] INFO  c.z.a.client.networking.Downloader - download finished : /md5list.txt
   Oct 18 09:28:28 srv2.example.com carbonio-avdb-updater[2628063]: 09:28:28.361 [ForkJoinPool.commonPool-worker-2] INFO  c.z.a.client.networking.Downloader - download starting : /securiteinfopdf.hdb
   Oct 18 09:28:29 srv2.example.com carbonio-avdb-updater[2628063]: 09:28:29.594 [ForkJoinPool.commonPool-worker-2] INFO  c.z.a.client.networking.Downloader - download finished : /securiteinfopdf.hdb
   ..
   Oct 18 09:28:44 srv2.example.com carbonio-avdb-updater[2628063]: 09:28:44.383 [pool-2-thread-1] INFO  c.z.a.client.networking.Downloader - download finished : /javascript.ndb
   Oct 18 09:28:51 srv2.example.com carbonio-avdb-updater[2628063]: 09:28:51.582 [AVDB Scheduler_Worker-1] INFO  c.z.a.c.processing.ProcessExecutor - Added entry [/opt/zextras/bin/zmprov mcf +carbonioClamAVDat>
   ..
   Oct 18 09:29:48 srv2.example.com carbonio-avdb-updater[2628063]: 09:29:48.930 [AVDB Scheduler_Worker-1] INFO  com.zextras.avdb.jobs.AvdbJob - ********************* F I N I S H E D ********************

.. note:: The above snippet it shortened for clarity.

The important information here are the **S T A R T I N G** and **F I N
I S H E D** messages, which sign the start and successful termination
of the signature update process.
The same two messages are present if no update is available and
downloaded::

  Oct 18 09:34:28 srv2.example.com carbonio-avdb-updater[2628063]: 09:34:28.017 [AVDB Scheduler_Worker-1] INFO  com.zextras.avdb.jobs.AvdbJob - ********************* S T A R T I N G ********************
  Oct 18 09:34:28 srv2.example.com carbonio-avdb-updater[2628063]: 09:34:28.019 [pool-21-thread-1] INFO  c.z.a.client.networking.Downloader - download starting : /md5list.txt
  Oct 18 09:34:28 srv2.example.com carbonio-avdb-updater[2628063]: 09:34:28.035 [pool-21-thread-1] INFO  c.z.a.client.networking.Downloader - download finished : /md5list.txt
  Oct 18 09:34:28 srv2.example.com carbonio-avdb-updater[2628063]: 09:34:28.039 [AVDB Scheduler_Worker-1] INFO  com.zextras.avdb.jobs.AvdbJob - ********************* F I N I S H E D ********************

.. card:: The update process in detail

   The signature update service maintains a list of the
   files/databases it downloads and their md5 checksums (*md5sum*) in
   file :file:`/opt/zextras/av_signatures/md5list.txt`, which is also
   referenced from the LDAP. All the downloaded databases are stored
   under the same :file:`/opt/zextras/av_signatures/` directory.

   The first task that the updater carries out is to download the
   :file:`md5list.txt` file and verify the md5sums of the signature
   databases; a new signature database is downloaded only when the
   md5sum in the file does not match the one of the local file. This
   also means that if a signature database is not present (e.g.,
   because it was deleted by mistake), it will be automatically
   downloaded.

   A new database can be added by simply adding a new database and its
   md5sum in the :file:`/opt/zextras/av_signatures/md5list.txt` file,
   while removing an entry from that file will make it unavailable to
   ClamAV.
