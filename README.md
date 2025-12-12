# star-puzzle
using UnityEngine;
using UnityEngine.UI; // Para UI de feedback

public class PuzzleManager : MonoBehaviour
{
    public string[] levels = { "G: Gerenciado", "F: Parcialmente Gerenciado", "E: Definido", "D: Quantitativamente Gerenciado", "C: Otimizando", "B: Inovador", "A: Excelência" };
    private int currentLevel = 0;
    public Text feedbackText; // Atribua um Text UI no Inspector

    void Start()
    {
        UpdateFeedback("Bem-vindo ao Star Puzzle! Resolva o puzzle do nível " + levels[currentLevel]);
    }

    public void SolvePuzzle()
    {
        currentLevel++;
        if (currentLevel < levels.Length)
        {
            UpdateFeedback("Puzzle resolvido! Avance para o nível " + levels[currentLevel] + ". Aprenda sobre processos MPS.BR.");
        }
        else
        {
            UpdateFeedback("Jogo completo! Você dominou o MPS.BR.");
        }
    }

    private void UpdateFeedback(string message)
    {
        if (feedbackText != null)
        {
            feedbackText.text = message;
        }
        Debug.Log(message);
    }
}
