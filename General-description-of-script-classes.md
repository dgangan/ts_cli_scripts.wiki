Scripts are using following classes to parse data obtained from CLI of components and process it:

* **CliParser()** - class that is used to parse cli output and to perform additional actions (e.g save to csv file)  
Methods signatures and short description:  
  * _**parse_bb_links**(str bb_links_output) -> list_  
It takes raw `bb links` output and returns an list with VSAT IDs
  * parse_output(raw_output, entry_id='') -> collections.OrderedDict()  
It takes raw
