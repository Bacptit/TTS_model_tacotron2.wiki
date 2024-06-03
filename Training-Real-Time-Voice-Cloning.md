synthesizer_preprocess_audio.py datasets_root --datasets_name LibriTTS --subfolders testing --no_alignments
python D:\AITF\RealTimeVoiceCloning\Real-Time-Voice-Cloning\synthesizer_preprocess_audio.py D:\AITF\custom_dataset --datasets_name data --subfolders test --no_alignments


    datasets_root:   datasets_root
    out_dir:         datasets_root\SV2TTS\synthesizer
    n_processes:     None
    skip_existing:   False
    hparams:
    no_alignments:   True
    datasets_name:   LibriTTS
    subfolders:      testing
	
synthesizer_preprocess_embeds.py datasets_root/SV2TTS/synthesizer

    synthesizer_root:      datasets_root\SV2TTS\synthesizer
    encoder_model_fpath:   encoder\saved_models\pretrained.pt
    n_processes:           4


synthesizer_train.py testing datasets_root/SV2TTS/synthesizer

	run_id:          testing
    syn_dir:         datasets_root/SV2TTS/synthesizer
    models_dir:      synthesizer/saved_models/
    save_every:      1000
    backup_every:    25000
    force_restart:   False
    hparams:


https://github.com/CorentinJ/Real-Time-Voice-Cloning/issues/437#issuecomment-666099538	

`datasets_root`
    `* LibriTTS`
        `* train-clean-100`
            `* speaker-001`
                `* book-001`
                    `* utterance-001.wav`
                    `* utterance-001.txt`
                    `* utterance-002.wav`
                    `* utterance-002.txt`
                    `* utterance-003.wav`
                    `* utterance-003.txt`