
# <span style="color:rgb(213,80,0)">Optogenetics</span>

This tutorial will demonstrate how to write optogenetics data.

# Creating an NWBFile object

When creating a NWB file, the first step is to create the **<samp>NWBFile</samp>** object using [**<samp>NwbFile</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/NwbFile.html).

```matlab
nwb = NwbFile( ...
    'session_description', 'mouse in open exploration',...
    'identifier', char(java.util.UUID.randomUUID), ...
    'session_start_time', datetime(2018, 4, 25, 2, 30, 3, 'TimeZone', 'local'), ...
    'general_experimenter', 'Last, First M.', ... % optional
    'general_session_id', 'session_1234', ... % optional
    'general_institution', 'University of My Institution', ... % optional
    'general_related_publications', 'DOI:10.1016/j.neuron.2016.12.011'); % optional
nwb
```

```TextOutput
nwb = 
  NwbFile with properties:
                                nwb_version: '2.2.2'
                           file_create_date: []
                                 identifier: '7b9cd7c5-4dee-4156-b4d6-41bc33cee67e'
                        session_description: 'mouse in open exploration'
                         session_start_time: {[2018-04-25T02:30:03.000000+02:00]}
                  timestamps_reference_time: []
                                acquisition: [0x1 types.untyped.Set]
                                   analysis: [0x1 types.untyped.Set]
                                    general: [0x1 types.untyped.Set]
                    general_data_collection: ''
                            general_devices: [0x1 types.untyped.Set]
             general_experiment_description: ''
                       general_experimenter: 'Last, First M.'
                general_extracellular_ephys: [0x1 types.untyped.Set]
     general_extracellular_ephys_electrodes: []
                        general_institution: 'University of My Institution'
                general_intracellular_ephys: [0x1 types.untyped.Set]
      general_intracellular_ephys_filtering: ''
    general_intracellular_ephys_sweep_table: []
                           general_keywords: ''
                                general_lab: ''
                              general_notes: ''
                       general_optogenetics: [0x1 types.untyped.Set]
                     general_optophysiology: [0x1 types.untyped.Set]
                       general_pharmacology: ''
                           general_protocol: ''
               general_related_publications: 'DOI:10.1016/j.neuron.2016.12.011'
                         general_session_id: 'session_1234'
                             general_slices: ''
                      general_source_script: ''
            general_source_script_file_name: ''
                           general_stimulus: ''
                            general_subject: []
                            general_surgery: ''
                              general_virus: ''
                                  intervals: [0x1 types.untyped.Set]
                           intervals_epochs: []
                    intervals_invalid_times: []
                           intervals_trials: []
                                 processing: [0x1 types.untyped.Set]
                                    scratch: [0x1 types.untyped.Set]
                      stimulus_presentation: [0x1 types.untyped.Set]
                         stimulus_templates: [0x1 types.untyped.Set]
                                      units: []
Warning: The following required properties are missing for instance for type "NwbFile":
    timestamps_reference_time 
```
# Adding optogenetic data[¶](http://localhost:63342/pynwb/docs/_build/html/tutorials/domain/ogen.html#adding-optogenetic-data)

The  **<samp>ogen</samp>** module contains two data types that you will need to write optogenetics data, [**<samp>OptogeneticStimulusSite</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/OptogeneticStimulusSite.html), which contains metadata about the stimulus site, and [**<samp>OptogeneticSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/OptogeneticSeries.html), which contains the values of the time series.


First, you need to create a [**<samp>Device</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/Device.html) object linked to the **<samp>NWBFile</samp>**:

```matlab
device = types.core.Device();
nwb.general_devices.set('Device', device);
```

Now, you can create and add an [**<samp>OptogeneticStimulusSite</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/OptogeneticStimulusSite.html). 

```matlab
ogen_stim_site = types.core.OptogeneticStimulusSite( ...
    'device', types.untyped.SoftLink(device), ...
    'description', 'This is an example optogenetic site.', ...
    'excitation_lambda', 600.0, ...
    'location', 'VISrl');

nwb.general_optogenetics.set('OptogeneticStimulusSite', ogen_stim_site);
```

With the [**<samp>OptogeneticStimulusSite</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/OptogeneticStimulusSite.html) added, you can now create and add a [**<samp>OptogeneticSeries</samp>**](https://neurodatawithoutborders.github.io/matnwb/doc/+types/+core/OptogeneticSeries.html). Here, we will generate some random data and specify the timing using <samp>rate</samp>. If you have samples at irregular intervals, you should use <samp>timestamps</samp> instead.

```matlab
ogen_series = types.core.OptogeneticSeries( ...
    'data', randn(20, 1), ...
    'site', types.untyped.SoftLink(ogen_stim_site), ...
    'starting_time', 0.0, ...
    'starting_time_rate', 30.0);  % Hz
nwb.stimulus_presentation.set('OptogeneticSeries', ogen_series);

nwb
```

```TextOutput
nwb = 
  NwbFile with properties:
                                nwb_version: '2.2.2'
                           file_create_date: []
                                 identifier: '7b9cd7c5-4dee-4156-b4d6-41bc33cee67e'
                        session_description: 'mouse in open exploration'
                         session_start_time: {[2018-04-25T02:30:03.000000+02:00]}
                  timestamps_reference_time: []
                                acquisition: [0x1 types.untyped.Set]
                                   analysis: [0x1 types.untyped.Set]
                                    general: [0x1 types.untyped.Set]
                    general_data_collection: ''
                            general_devices: [1x1 types.untyped.Set]
             general_experiment_description: ''
                       general_experimenter: 'Last, First M.'
                general_extracellular_ephys: [0x1 types.untyped.Set]
     general_extracellular_ephys_electrodes: []
                        general_institution: 'University of My Institution'
                general_intracellular_ephys: [0x1 types.untyped.Set]
      general_intracellular_ephys_filtering: ''
    general_intracellular_ephys_sweep_table: []
                           general_keywords: ''
                                general_lab: ''
                              general_notes: ''
                       general_optogenetics: [1x1 types.untyped.Set]
                     general_optophysiology: [0x1 types.untyped.Set]
                       general_pharmacology: ''
                           general_protocol: ''
               general_related_publications: 'DOI:10.1016/j.neuron.2016.12.011'
                         general_session_id: 'session_1234'
                             general_slices: ''
                      general_source_script: ''
            general_source_script_file_name: ''
                           general_stimulus: ''
                            general_subject: []
                            general_surgery: ''
                              general_virus: ''
                                  intervals: [0x1 types.untyped.Set]
                           intervals_epochs: []
                    intervals_invalid_times: []
                           intervals_trials: []
                                 processing: [0x1 types.untyped.Set]
                                    scratch: [0x1 types.untyped.Set]
                      stimulus_presentation: [1x1 types.untyped.Set]
                         stimulus_templates: [0x1 types.untyped.Set]
                                      units: []
Warning: The following required properties are missing for instance for type "NwbFile":
    timestamps_reference_time 
```

Now you can write the NWB file.

```matlab
nwbExport(nwb, 'ogen_tutorial.nwb');
```
