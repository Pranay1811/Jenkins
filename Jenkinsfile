
stage('Install & Test') {
  steps {
    bat '''
    python -m venv venv
    call venv\\Scripts\\activate.bat
    pip install -r requirements.txt
    pytest -q
    '''
  }
}
