Initialization
--------------

To start using the library, first import ``Ingestor`` and ``Edgar``

::

    from ingestor import Ingestor, Edgar

Simple Download Workflow
-----------------------

First specific what kind of files using the new ``Edgar`` basic object

::

    ingestor = Ingestor()
    edgar = Edgar("xbrl")

``xbrl`` or ``html`` are currently supported

Then pass ``ingest_stock()`` with a stock ticker to ingest and a directory to store the downloaded docs into ``file_downloader()``

ingestor.file_downloader(edgar.ingest_stock("AAPL"), downloaded_docs_directory)